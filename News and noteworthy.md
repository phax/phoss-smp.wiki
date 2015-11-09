#Releases

v4.0.3 - work in progress
  * Fixed a severe bug - the SML deletion of service groups did not work with the SQL backend - the XML backend is not affected!
  * A new page "Tasks and problems" showing potential mis-configuration and action items for all service groups was added

v4.0.2 - 2015-11-05
  * Added the configuration option `smp.rest.writableapi.disabled` to disable the non-standard writable REST API programmatically. See [[Configuration]] for details.
  * Updated the SML client so that it works with the new CIPA SMK 3.0.0 (passing SMP-ID when deleting a participant)

v4.0.1 - 2015-10-08
  * fixed a problem that some signed serialized REST responses could not be validated correctly
   
v4.0.0 - 2015-10-04
  * Initial version with management GUI and replaceable backend
