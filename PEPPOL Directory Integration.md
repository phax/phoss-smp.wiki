This page describes what to do to enable PEPPOL Directory Integration in the PEPPOL SMP Server.

To see more of the PEPPOL Directory software look at [peppol-directory GitHub project](https://github.com/phax/peppol-directory).

## REST API
The details on the PEPPOL Directory specific API are on the [REST API] page. 

## smp-server.properties

Note: since v5.0.0-rc1 the settings presented here can be modified directly in the GUI.

Add the following properties to `smp-server.properties`:
  * **`smp.peppol.directory.integration.enabled=true`**: enable the integration
  * **`smp.peppol.directory.hostname=http://pyp.helger.com`**: the host name of the PEPPOL Directory server. This is the default value if you don't set the property. The current default value is just temporary as this is the "demo" server.
  
## pd-client.properties
Add a new configuration file called `pd-client.properties` (PEPPOL Directory Client properties). The resolution rules are:
  1. Check for the value of the system property `peppol.pd.client.properties.path`
  2. Check for the value of the system property `pd.client.properties.path`
  3. The filename `private-pd-client.properties` in the root of the classpath
  4. The filename `pd-client.properties` in the root of the classpath

It must have the following properties:
```
keystore.path         = keystore/keystore.jks
keystore.password     = peppol
keystore.key.alias    = smp keypair
keystore.key.password = peppol
```

All property values must be identical to the ones from `smp-server.properties`:
  * `keystore.path` corresponds to `smp.keystore.path`
  * `keystore.password` corresponds to `smp.keystore.password`
  * `keystore.key.alias` corresponds to `smp.keystore.key.alias`
  * `keystore.key.password` corresponds to `smp.keystore.key.password`
