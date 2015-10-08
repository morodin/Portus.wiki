Our [Portus](https://github.com/SUSE/Portus) configuration uses the docker approach.

We run three containers on a system with firewalld and selinux, all services are configured to use secure connection and authenticate against out LDAP infrastructure. To run this scenario, we needed to configure the system and the Portus application a bit different than described on the wiki page of the project. 

We were faced with two main challenges:

1. Using SSL required NGinx to be included in the scenario. This was done by adding NGinx to the Portus container. 
2. Reaching the service using the same hostname `dregistry.example.com`, allowing the services to communicate not through docker links but through the external name. 

## System configuration

### SELinux

SELinux cased a few problems in our docker environment. These problems could be solved by running SELinux in permissive mode, creating a new SELinux module and permanently loading it.

```
setenforce 0
systemctl start  docker
systemctl stop docker
audit2allow -a -M docker_local
semodule -i docker_local.pp
setenforce 1
```

(Attention: Be careful with the created SELinux module file. Check to ensure it contains only information you absolutely need.)

### Firewalld

Depending on your default zone configuration, you may not be able to communicate between your docker images using the same service (host-) name.

We added to service definitions to the firewall configuration: `portus.xml` and `docker-registry.xml`:

```
portus.xml
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>Portus</short>
  <description>Portus Docker Registry Web Interface</description>
  <port protocol="tcp" port="3000"/>
</service>
```

```
docker-registry.xml
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>Docker Registry</short>
  <description>Private docker registry</description>
  <port protocol="tcp" port="5000"/>
</service>
```

Based on this, we created a zone file for the docker interface and added the same services to the zone for the standard host interface:

```
<?xml version="1.0" encoding="utf-8"?>
<zone>
  <short>Docker Internal</short>
  <description>Docker internal firewall</description>
  <interface name="docker0"/>
  <service name="docker-registry"/>
  <service name="portus"/>
</zone>
```

We made sure that this assignment was reboot save.

## DockerFile Changes

The docker containers for Portus include a registry, a db and the Portus container itself. We left the first two untouched, but had to change the Portus container to include NGinx. Our way might be quite wrong, and if so, please contact us.

```
Dockerfile
FROM rails:4.2.2
MAINTAINER Flavio Castelli <fcastelli@suse.com>

RUN apt-get update
RUN apt-get install -y wget tcpdump curl nginx

RUN mkdir /portus
...
```

We included the command to install nginx (and some helpful tools).

Additional it was necessary to change the default nginx config to our needs. Normally, the swapping of the file could be done in the container, but we had some problem with it and included it in the start code for the portus container. 

## docker-compose.yml

The docker-compose file had to be adapted, because:

* SELinux required different syntax (adding `:z` option)
* using our own certificates
* using host provided paths and binding them to the containers
* different start commands

Our directory structure used for the deployment looks like this:
```
- opt
  \- mysql 
  \- docker-registry
    \- data
    \- certs
  \- Portus
    \- nginx
    \- docker\registry
```

The complete file looks like:
```
web:
  restart: always
  extends:
    file: docker/compose-common.yml
    service: web
  volumes:
    - /opt/Portus:/portus:z
    - /opt/docker-registry/certs:/certs:z
  environment:
    PRIVATE_KEY_PATH: /certs/dregistry.example.com-key.pem
  links:
    - db
  command: /portus/bin/web_entry.sh

db:
  restart: always
  image: mariadb
  environment:
    MYSQL_ROOT_PASSWORD: xxxx
  volumes:
    - /export/mysql:/var/lib/mysql:z

registry:
  restart: always
  extends:
    file: docker/compose-common.yml
    service: registry
  volumes:
    - /opt/docker-registry/data:/registry_data:z
    - /opt/docker-registry/certs:/certs:z
    - /opt/Portus/docker/registry:/registry:z
  entrypoint: /registry/entry.sh
  env_file: docker/environment
  links:
    - web
  ports:
    - 5001:5001 # required to access debug service
```

### bin\web_entry.sh

Running both thin and nginx required us to start both in the Portus container. We do this in the `web_entry.sh` script:

```
thin start -C config/thin.yml -d
if [ -f /etc/nginx/nginx.conf ] ; then
        # we need to do a little bit configuring
        rm -f /etc/nginx/nginx.conf
        ln -s /portus/nginx/nginx.conf /etc/nginx/nginx.conf
        ln -s /portus/nginx/sites-enabled/portus /etc/nginx/sites-enabled/
fi
nginx
```

### config\thin.yml, nginx.conf, sites-enabled/portus

There is already an existing Wiki-Entry describing the  [NGinx/Thin Setup](https://github.com/SUSE/Portus/wiki/An-NGinx-setup). Just for completeness, the following configuration files are used:

```
config/thin.yml
servers: 2
onebyone: true
socket: /portus/tmp/sockets/thin.sock
```

The Ngnix configuration had to include the 'daemon off' to have nginx running as process inside the docker environment.
```
nginx.conf
user root root;
worker_processes 2;
daemon off;

events {
  worker_connections 1024;
}

http {
  include       mime.types;
  default_type  application/octet-stream;
  charset       UTF-8;

  # Some basic config.
  server_tokens off;
  sendfile      on;
  tcp_nopush    on;
  tcp_nodelay   on;

  # On timeouts.
  keepalive_timeout     65;
  client_header_timeout 240;
  client_body_timeout   240;
  fastcgi_read_timeout  249;
  reset_timedout_connection on;

  # And finally include the enabled sites.
  include /portus/nginx/sites-enabled/*;
}
```

For the Nginx Portus configuration, we followed the example, added the certificates and had to change the 
`proxy_set_header Host` to include the port number.
```
sites-enabled/portus
# We use Thin with two listening sockets. This way we avoid problems as the one
# described in: https://github.com/SUSE/Portus/issues/373.
upstream portus {
  server unix:///portus/tmp/sockets/thin.0.sock max_fails=1 fail_timeout=15s;
  server unix://portus/tmp/sockets/thin.1.sock max_fails=1 fail_timeout=15s;
}

server {
  listen 3000 ssl spdy;
  server_name dregistry.example.com;

  ##
  # SSL

  ssl on;

  # Certificates
  ssl_certificate /certs/dregistry.pem;
  ssl_certificate_key /certs/dregistry.example.com-key.pem;

  # Enable session resumption to improve https performance
  # http://vincent.bernat.im/en/blog/2011-ssl-session-reuse-rfc5077.html
  ssl_session_cache shared:SSL:10m;
  ssl_session_timeout 10m;

  # Enables server-side protection from BEAST attacks
  # http://blog.ivanristic.com/2013/09/is-beast-still-a-threat.html
  ssl_prefer_server_ciphers on;

  # Disable SSLv3 (enabled by default since nginx 0.8.19)
  # since it's less secure than TLS
  # http://en.wikipedia.org/wiki/Secure_Sockets_Layer#SSL_3.0
  ssl_protocols TLSv1 TLSv1.1 TLSv1.2;

  # Ciphers chosen for forward secrecy and compatibility.
  #
  # http://blog.ivanristic.com/2013/08/configuring-apache-nginx-and-openssl-for-forward-secrecy.html
  ssl_ciphers 'EECDH+ECDSA+AESGCM EECDH+aRSA+AESGCM EECDH+ECDSA+SHA384 EECDH+ECDSA+SHA256 EECDH+aRSA+SHA384 EECDH+aRSA+SHA256 EECDH+aRSA+RC4 EECDH EDH+aRSA RC4
!aNULL !eNULL !LOW !3DES !MD5 !EXP !PSK !SRP !DSS';

  # SPDY config
  spdy_headers_comp 1;

  ##
  # Log

  access_log /var/log/nginx/access.log;
  error_log /var/log/nginx/error.log;

  ##
  # Docker-specific stuff.

  proxy_set_header Host $http_host;   # required for Docker client sake
  proxy_set_header X-Forwarded-Host $host;
  proxy_set_header X-Real-IP $remote_addr;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Scheme $scheme;

  # disable any limits to avoid HTTP 413 for large image uploads
  client_max_body_size 0;

  # required to avoid HTTP 411: see Issue #1486
  # (https://github.com/docker/docker/issues/1486)
  chunked_transfer_encoding on;

  ##
  # Custom headers.

  # Adding HSTS[1] (HTTP Strict Transport Security) to avoid SSL stripping[2].
  #
  # [1] https://developer.mozilla.org/en-US/docs/Security/HTTP_Strict_Transport_Security
  # [2] https://en.wikipedia.org/wiki/SSL_stripping#SSL_stripping
  add_header Strict-Transport-Security "max-age=31536000; includeSubDomains";

  # Don't allow the browser to render the page inside a frame or iframe
  # and avoid Clickjacking. More in the following link:
  #
  # https://developer.mozilla.org/en-US/docs/HTTP/X-Frame-Options
  add_header X-Frame-Options DENY;

  # Disable content-type sniffing on some browsers.
  add_header X-Content-Type-Options nosniff;

  # This header enables the Cross-site scripting (XSS) filter built into
  # most recent web browsers. It's usually enabled by default anyway, so the
  # role of this header is to re-enable the filter for this particular
  # website if it was disabled by the user.
  add_header X-XSS-Protection "1; mode=block";

  ##
  # Location

  location / {
    proxy_pass http://portus;
    proxy_read_timeout 900;
    proxy_set_header Host $host:3000;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_buffering on;
    auth_basic off;
  }
}
```

## Secrects

Our `secrets.yml` included our private key and the FQDN:
```
development:
  secret_key_base: xxxx
  encryption_private_key_path: '/certs/dregistry.example.com-key.pem'
  machine_fqdn: 'dregistry.example.com'
  portus_password: 'xxxx'
```

## Registry configuration

The last file we changed was the `config.yml` for the registry. We had to try to get the realm/issuer information right:

```
docker/registry/config.yml
version: 0.1
loglevel: debug
storage:
  filesystem:
    rootdirectory: /registry_data
  delete:
    enabled: true
http:
  addr: 0.0.0.0:5000
  debug:
    addr: 0.0.0.0:5001
  tls:
    certificate: /certs/dregistry.pem
    key: /certs/dregistry.example.com-key.pem
auth:
  token:
    realm: https://dregistry.example.com:3000/v2/token
    service: dregistry.example:5000
    issuer: dregistry.example.com
    rootcertbundle: /certs/dregistry.pem
notifications:
  endpoints:
    - name: portus
      url: https://dregistry.example:3000/v2/webhooks/events
      timeout: 500ms
      threshold: 5
      backoff: 1s
```