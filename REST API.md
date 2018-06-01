## Public REST API

The service is implemented as a REST interface using the [Jersey framework](http://jersey.java.net/).
See the [PEPPOL SMP specification](https://joinup.ec.europa.eu/svn/peppol/PEPPOL_EIA/1-ICT_Architecture/1-ICT-Transport_Infrastructure/13-ICT-Models/ICT-Transport-SMP_Service_Specification-110.pdf) for details on the intention of the REST URL paths.

The implementation contains a few main REST classes, one for each path for which one can make queries:
  * `/{ServiceGroupId}` is implemented in the `com.helger.peppol.smpserver.rest.ServiceGroupInterface` class.
  * `/{ServiceGroupId}/services/{DocumentTypeId}`
    is implemented in the `com.helger.peppol.smpserver.rest.ServiceMetadataInterface` class. The signature is added directly inside the respective methods.
  * `/list/{UserId}` is implemented in the `com.helger.peppol.smpserver.rest.ListInterface` class.
  <br>**Note**: this interface extends the official specification.
  <br>**Note**: this interface is available in PEPPOL SMP mode.
  <br>**Note**: this interface is available in BDXR SMP mode from v5.0.4
  * `/complete/{ServiceGroupId}` is implemented in the `com.helger.peppol.smpserver.rest.CompleteServiceGroupInterface` class.
  <br>**Note**: this interface extends the official specification.
  <br>**Note**: this interface is available in PEPPOL SMP mode.
  <br>**Note**: this interface is available in BDXR SMP mode from v5.0.4
  * `/businesscard/{ServiceGroupId}` is implemented in the `com.helger.peppol.smpserver.rest.BusinessCardInterface` class.
  <br>**Note**: this interface extends the official SMP specification.
  <br>**Note**: this interface is required for interoperability with the PEPPOL Directory.

The `list` interface is not part of the SMP specification and is used for getting a 
list of registered service groups for a given user. 
The `complete` interface is also not part of the specification and is used for getting 
the service group as well as all the service metadata for that group in a single call.
Further the `PUT` and `DELETE` operations have also been implemented for 
`ServiceGroupInterface` and `ServiceMetadataInterface`.
These four interfaces make use of the managers contained in class `com.helger.peppol.smpserver.domain.SMPMetaManager`
to access the SMP data.

## Modifying REST API
Some REST APIs are available to modify data within the SMP.
Those APIs are **not standardized** by the PEPPOL SMP specifications and therefore are described here.
Those APIs are available for both PEPPOL and OASIS BDXR specifications. 

Note: all writing REST APIs can be disabled in the configuration file using the `smp.rest.writableapi.disabled` property (since 4.0.2). See [[Configuration]] for details. Since version 5 the writable API can also be enabled or disabled in the settings of the GUI.

All modifying REST APIs are either using HTTP `PUT` or HTTP `DELETE` for creating/updating or for deleting elements.
As the SMP itself running without transport security these modifying methods require an HTTP BasicAuth header.

**Note**: to send an HTTP Basic Auth header you must provide an HTTP header called 
`Authorization` with a value like created by the following pseudo code:
```
"Basic " + Base64.encode (userName + ":" + password)
```
Please see section on security considerations how to handle BasicAuth proper and secure.

  * `ServiceGroupInterface`
    * `PUT /{ServiceGroupId}`
      <br>*Expected body*: A `ServiceGroupType` object as specified by the SMP XSD.
      <br>*Description*: create a new service group.
    * `DELETE /{ServiceGroupId}`
      <br>*Expected body*: none
      <br>*Description*: Delete the whole service group with the specified service group ID. Implicitly deletes all related elements as well.
  * `ServiceMetadataInterface`
    * `PUT /{ServiceGroupId}/services/{DocumentTypeId}`
      <br>*Expected body*: A `ServiceMetadataType` object as specified by the SMP XSD.
      <br>*Description*: Define the AP endpoint URL etc. for a certain participant and a certain document type.
      <br>*Note*: This will overwrite all existing processes and endpoints for this participant and document type!
    * `DELETE /{ServiceGroupId}/services/{DocumentTypeId}`
      <br>*Expected body*: none.
      <br>*Description*: Delete all participant information for the specified document type
  * `BusinessCardInterface`
    * `PUT /businesscard/{ServiceGroupId}` (since v5.0.2)
      <br>*Expected body*: A business card in XML format as defined by the PEPPOL Directory Business Card XSD. See https://github.com/phax/peppol-directory/tree/master/peppol-directory-businesscard/src/main/resources/schemas - currently both the 20160112 and the 20161123 version are supported.
      <br>*Description*: Create or update the business card of the specified service group
    * `DELETE /businesscard/{ServiceGroupId}` (since v5.0.2)
      <br>*Expected body*: none.
      <br>*Description*: Delete the business card of the specified service group 
      
## Security considerations
As the SMP is publicly available on HTTP port 80 and does not require a client certificate 
or anything the like it especially the modifying actions (HTTP `PUT` and `DELETE`)
must be handled with special care to avoid man in the middle attacks.
Even though HTTP BasicAuth is used this is not really added security, as the username and password 
are only Base64 encoded - which is easily decodable - and are therefore vulnerable to 
Man in the Middle attacks.

The recommended scenario is to *additionally* configure the SMP to run on HTTPS (on any port other than 80), 
and do the modifying actions only via HTTPS. BasicAuth is required anyway but the data is not 
readable by third-parties because of the underlying transport security.
This is something that is currently technically not available but should be used as a convention 
when running an SMP with this implementation.
For a future release it may be of value when the modifying actions are presented with a separate 
path prefix (e.g. `/secure`) which can than easily be used to forward all HTTP request 
on `/secure/*` to HTTPS automatically.
