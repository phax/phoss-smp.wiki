# Running a phoss SMP

After starting up the SMP and navigating to the respective address in your browser (e.g. `http://localhost:8080/smp` or `http://localhost:80` for local testing, or `https://smp.example.org` for a public Peppol production server - whatever address and port you are using) you will see an overview of all service groups managed on this server.

## Default login

To login to the management area use the username `admin@helger.com` and the password `password` for the initial login. Afterwards modify this in the user management!
This user is not created, if the configuration property `smp.security.predefined.create` is set to `false` (since v8.8.0).

# General requirements

## Peppol SMP specification

According to the Peppol SMP specification (since version 1.4.0 from 2025-02-06, chapter 5.1 "The use of HTTPS") an SMP **MUST** run in the root of a domain (like `https://smp.example.org`), **MUST** use TLS (HTTPS) and **MUST** be operated on **port 443**.
Note: previous versions of the specification required plain HTTP on port 80 and even forbade HTTPS for the GET requests - this was reversed with version 1.4.0, where TLS became mandatory.
See the [latest Peppol SMP Specification](https://docs.peppol.eu/edelivery/) for confirmation and the [[Security]] page for details.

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

You may use the default WAR file for your SMP server if you specify the absolute paths to the `application.properties` configuration via the respective system properties `config.resource`, `config.resources`, `config.file` or `config.url` when you start your application server.
See https://github.com/phax/ph-commons/wiki/ph-config for the details of the configuration resolution logic.
See [[Configuration]] for the content of the SMP configuration file.

Example system properties when the file resides in directory `/var/smpserver/`: 

```
-Dconfig.file=/var/smpserver/application.properties
```

If the Directory integration is enabled, the Directory configuration should reside in the same file.

Note: in case of external properties files *all* data paths in the configuration files (like keystore or truststore paths) **should** be specified *absolute*.

See also [security related configuration items](Security#application-configuration). 
