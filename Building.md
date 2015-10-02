#Building the peppol-smp-server

This is a pure Java project that does not require any external dependency.

##Prerequisites
To build it you need the following prerequisites:
   * Java 1.7 or higher - 32 or 64 bit does not matter
   * [Apache Maven](http://maven.apache.org) 3.x - the later the better
   
This project is developed on Windows and successfully running on Linux environments, so building on Linux should also work, even though it was not tested.

##Build process
Locate the base folder of the project (the one containing only a pom.xml and the sub-projects) and call `mvn clean install`.
Afterwards the final web application (*.war) resides in the folder `peppol-smp-server-webapp/target`.

If the build fails because a depending Java library (like ph-oton) is in a SNAPSHOT version please grab the source of the respective projects and build them yourself. Anyway, releases never depend on SNAPSHOT versions.
