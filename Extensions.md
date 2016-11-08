The SMP server is extensible in certain ways.

# Creating a new backend
A backend defines how the data is persisted (e.g. in a database, file system etc.).

What you basically need to do is the following:
  * Ideally create a new sub-project (like `peppol-smp-server-xml`)
  * Implement the class `com.helger.peppol.smpserver.domain.ISMPManagerProvider` in your project (the manager factory)
  * Add your project to the dependencies of `peppol-smp-server-webapp`
  * Integrate the choice in class `com.helger.peppol.smpserver.servlet.SMPWebAppListener` (look for `XMLManagerProvider` as an example)

 