All projects of the `peppol-smp-server` require at least Java 1.6. The dependent libraries require e.g. Java 1.6 or Java 1.7.
I'm running the SMP server myself with Java 1.8 so you are on the safe side :)

To work with the source code Eclipse is the preferred way to do so. Together with the sources, Eclipse 4.5 project files are provided.
It is suggested to use the J2EE Version of Eclipse as it ships with the Maven integration (m2e) which is recommended to be used.

See [[Building]] for more details on building the sources.

# Running
The `peppol-smp-server-webapp` project is your entry to the SMP. It contains the required REST interface as well as the user interface (UI).
You can even run the SMP from within Eclipse without some cumbersome Tomcat configuration. Instead run the class `com.helger.peppol.smpserver.standalone.RunInJettySMPSERVER` which spawns an embedded Jetty and launches the application. By default the SMP listens on `http://localhost:80`. In case port 80 is already used on your machine, simple edit the line `aConnector.setPort (80);` in the `RunInJettySMPSERVER` class. To stop the running Jetty gracefully you may execute `JettyStopSMPSERVER` from within Eclipse. Alternatively you may simply kill the running application and restart it.

# Configuration
Before you launch the application for the first time, you might want to configure it. Please read [[Configuration]] for all details. For development it is recommended to leave the file `webapp.properties` as it is. Only the `smp-server.properties` must be modified. For sanity reasons the SMP server first looks for a file called `private-smp-server.properties` before `smp-server.properties` is read so the "private-" file has precedence. I use this to have my production properties separated from my development properties.

# Project structure
  * `peppol-smp-server-library` contains all classes that are generic and not backend specific. The different backends must make use of these classes.
  * `peppol-smp-server-sql` is the (My)SQL backend of the SMP server. It depends on the server library.
  * `peppol-smp-server-xml` is the XML backend of the SMP server. It depends on the server library.
  * `peppol-smp-server-webapp` is the main web application that includes both backends and you can choose from at runtime via [[Configuration]] properties

# Creating a new backend
What you basically need to do is the following:
  * Ideally create a new project
  * Implement the class `com.helger.peppol.smpserver.domain.ISMPManagerProvider` in your project (the manager factory)
  * Add your project to the dependencies of `peppol-smp-server-webapp`
  * Integrate the choice in class `com.helger.peppol.smpserver.servlet.SMPWebAppListener` (look for SQLManagerProvider as an example)
