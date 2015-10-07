Our [Portus](https://github.com/SUSE/Portus) configuration uses the docker approach.

We run three containers on a system with firewalld and selinux, all services are configured to use secure connection and authenticate against out LDAP infrastructure. To run this scenario, we needed to configure the system and the Portus application a bit different than described on the wiki page of the project. 

The host system configuration can be found here.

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
