# Running a phoss SMP

After starting up the SMP and navigating to the respective address in your browser (e.g. `http://localhost:8080/smp` or `http://localhost:80` or `http://smp.example.org` - whatever address and port you are using) you will see an overview of all service groups managed on this server.

## Default login

To login to the management area use the username `admin@helger.com` and the password `password` for the initial login. Afterwards modify this in the user management!

# General requirements

## Peppol SMP specification

According to the Peppol specification an SMP **MUST** run in the root of a domain (like `http://smp.example.org`) and must use port 80. Additionally https **MUST NOT** be used for the GET requests defined by the SMP specification (because the responses are electronically signed anyway).

## OASIS SMP specification

The OASIS SMP specification in combination with the OASIS BDXL specification allows for the usage of an SMP under arbitrary URLs (different protocols, domains, contexts and ports).

## Reverse Proxy Server specifics

Please see the special requirements for different application servers before deploying:
  * [[Apache httpd]]
  * [[nginx]]
  * [[IIS]]

## Application Server specifics

Please see the special requirements for different application servers before deploying:
  * [[Apache Tomcat]]
  * [[WildFly]]
  * [[Oracle WebLogic]]

# Production configuration

You may use the default WAR file for your SMP server if you specify the absolute paths to `webapp.properties` and `smp-server.properties` via the respective system properties `peppol.smp.webapp.properties.path` (or `smp.webapp.properties.path`) and `peppol.smp.server.properties.path` (or `smp.server.properties.path`) when you start your application server. See [[Configuration]] for the content of the configuration files.

Example system parameters where both files are in directory `/var/smpserver/`: 

```
-Dpeppol.smp.webapp.properties.path=/var/smpserver/webapp.properties
-Dpeppol.smp.server.properties.path=/var/smpserver/smp-server.properties
```

If the Peppol Directory integration is enabled you may want to add the path to the `pd-client.properties` also via system parameters like this:

```
-Dpeppol.pd.client.properties.path=/var/smpserver/pd-client.properties
```

Please note that in case of external properties files *all* data paths in the configuration files must also be specified *absolute*.

See also [security related configuration items](Security#application-configuration). 
