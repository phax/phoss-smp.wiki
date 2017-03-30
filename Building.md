This is a pure Java project that does not require any external (non-Java) dependency.

## Prerequisites
To build it you need the following prerequisites:
   * Java 1.8 or higher - 32 or 64 bit does not matter
   * [Apache Maven](http://maven.apache.org) 3.x for building - the later the better
   
This project is developed on Windows and successfully running on Linux environments, so building on Linux should also work, even though it was not tested.

## Build process
Locate the base folder of the project (the one containing only a pom.xml and the sub-projects) and call `mvn clean install`.
Afterwards the final web application (*.war) resides in the folders (depending on the version):
  * For version 5.0.1 and on:
    * `peppol-smp-server-webapp-sql/target`
    * `peppol-smp-server-webapp-xml/target`
  * For versions up to and including 5.0.0:
    * `peppol-smp-server-webapp/target`

If the build fails because a depending Java library (like ph-oton) is in a SNAPSHOT version please grab the source of the respective projects and build them yourself. Anyway, releases never depend on SNAPSHOT versions.
