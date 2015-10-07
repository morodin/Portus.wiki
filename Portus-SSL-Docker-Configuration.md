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
```
