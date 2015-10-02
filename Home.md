Welcome to the `peppol-smp-server` wiki!

*This wiki is currently work in progress*

This is an SMP (Service Metadata Publisher) server to be used in the PEPPOL transport infrastructure.
An SMP is part of the PEPPOL registry infrastructure and can handle the registry for multiple Access Points (APs).
It is queried upon document exchange for the correct endpoint URL to deliver the document to.
The endpoint URL depends on the participant identifier, the document type identifier, the process identifier and the used transport protocol.
Please see the official [PEPPOL SMP specification](https://joinup.ec.europa.eu/svn/peppol/PEPPOL_EIA/1-ICT_Architecture/1-ICT-Transport_Infrastructure/13-ICT-Models/ICT-Transport-SMP_Service_Specification-110.pdf) for all the details.

This project was initially forked from the CIPA SMP 2.2.3 because I was unhappy with the development. Compared to the CIPA SMP the following enhancements are present in this SMP:
  * It provides a management GUI where you can create/edit/delete your users, service groups and endpoints.
  * Alternatively to the SQL backend it offers an XML backend which does not require any database and therefore has less operational costs.
  * It uses Jersey 2.x instead of the old Jersey 1.x
  
If you have specific questions, don't hesitate to contact me by email (philip[at]helger.com) or Twitter (@philiphelger).

#Screenshots
![SMP public area example](https://raw.githubusercontent.com/wiki/phax/peppol-smp-server/images/smp-public.png)

#Download
This project is available both as Java sources as well as in binary form on Maven central.

Please note: the management GUI was first present in version 4.0.0 of the SMP server!

## Source releases
The sources of this project are completely hosted on GitHub.
The HEAD revision is directly visible at [peppol-smp-server](https://github.com/phax/peppol-smp-server) - just clone it and progress.
The last released version and old versions are available on the [releases](https://github.com/phax/peppol-smp-server/releases) page.
See [[Building]] for details on the source building process.  

## Binary releases
Binary releases of the SMP server can be found on Maven Central.
See http://repo1.maven.org/maven2/com/helger/peppol-smp-server/ and choose the version you are looking for.
The WAR file contains all relevant dependencies (JAR files) but requires [[Configuration]]!

#CIPA compatibility
The SQL backend is fully compatible with the one used by CIPA, so you can use this SMP server as a replacement. Just adopt the JDBC parameters of this SMP server and your fine.

Internally the structure of the DB metamodel was slightly adopted. E.g. the "endpoint reference" is no longer part of the service metadata primary key.
Also please note that old versions of the CIPA SMP server ship with incompatible data types in the .sql file. Please ensure that all columns with the data type `BLOB` are changed to data type `TEXT` (for MySQL).

#History
Before version 4 of this project two different web applications existed: `peppol-smp-server` which had the SQL backend and `peppol-smp-server-lightweight` which used the XML backend and provided a small management GUI. I decided to merge these two versions to have the advantage of the GUI for both backends.
