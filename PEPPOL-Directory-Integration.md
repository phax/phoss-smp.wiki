This page describes what to do to enable PEPPOL Directory Integration in the PEPPOL SMP Server.

To see more of the PEPPOL Directory software look at [peppol-directory GitHub project](https://github.com/phax/peppol-directory).

## REST API
The details on the PEPPOL Directory specific API are on the [[REST API]] page.

## Database update
The details of the expected database tables can be found on the [[Upgrade Guide V5]] page.

## Configuration
### smp-server.properties
Note: since v5.0.0-rc1 the settings presented here can be modified directly in the GUI.

Add the following properties to `smp-server.properties`:
  * **`smp.peppol.directory.integration.enabled=true`**: enable the integration
  * **`smp.peppol.directory.hostname=https://directory.peppol.eu`**: the host name of the PEPPOL Directory server. This is the default value if you don't set the property. The current default value is just temporary as this is the "demo" server.
    <br>*Note:* the default value before v5.0.3 was `http://pyp.helger.com`.
  
See [[Configuration]] for further details.
  
### pd-client.properties
The details of the PEPPOL Directory client configuration file `pd-client.properties` can be found in the respective [[Configuration]] section. 
