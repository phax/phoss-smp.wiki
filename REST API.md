## Public REST API

The service is implemented as a REST interface.
See the [Peppol SMP specification](https://docs.peppol.eu/edelivery/smp/ICT-Transport-SMP_Service_Specification-110.pdf) for details on the intention of the REST URL paths.

The implementation contains a few main REST classes, one for each path for which one can make queries:
  * `/{ServiceGroupId}` is implemented in the `com.helger.phoss.smp.rest.APIExecutorServiceGroup*` classes.
  * `/{ServiceGroupId}/services/{DocumentTypeId}`
    is implemented in the `com.helger.phoss.smp.rest.APIExecutorServiceMetadata*` classes. The signature is added directly inside the respective methods.
  * `/list/{UserId}` is implemented in the `com.helger.phoss.smp.rest.APIExecutorListGet` class.
  <br>**Note**: this interface extends the official specification.
  <br>**Note**: this interface is available in Peppol SMP mode.
  <br>**Note**: this interface is available in BDXR SMP mode from v5.0.4
  * `/complete/{ServiceGroupId}` is implemented in the `com.helger.phoss.smp.rest.APIExecutorCompleteServiceGroupGet` class.
  <br>**Note**: this interface extends the official specification.
  <br>**Note**: this interface is available in Peppol SMP mode.
  <br>**Note**: this interface is available in BDXR SMP mode from v5.0.4
  * `/businesscard/{ServiceGroupId}` is implemented in the `com.helger.phoss.smp.rest.APIExecutorBusinessCard*` classes.
  <br>**Note**: this interface extends the official SMP specification.
  <br>**Note**: this interface is required for interoperability with the Peppol Directory.

The `list` interface is not part of the SMP specification and is used for getting a 
list of registered service groups for a given user. 
The `complete` interface is also not part of the specification and is used for getting 
the service group as well as all the service metadata for that group in a single call.
Further the `PUT` and `DELETE` operations have also been implemented for 
`APIExecutorServiceGroup*` and `APIExecutorServiceMetadata*`.

## Modifying REST API

Some REST APIs are available to modify data within the SMP.
Those APIs are **not standardized** by the Peppol SMP specifications and therefore are described here.
Those APIs are available for both Peppol and OASIS BDXR specifications. 

Note: all writing REST APIs can be disabled in the configuration file using the `smp.rest.writableapi.disabled` property (since 4.0.2). See [[Configuration]] for details. Since version 5 the writable API can also be enabled or disabled in the settings of the GUI.

All modifying REST APIs are either using HTTP `PUT` or HTTP `DELETE` for creating/updating or for deleting elements.
As the SMP itself running without transport security these modifying methods require an HTTP BasicAuth header.

**Note**: to send an HTTP Basic Auth header you must provide an HTTP header called 
`Authorization` with a value like created by the following pseudo code:
```java
"Basic " + Base64.encode (userName + ":" + password)
```
Please see section on security considerations how to handle BasicAuth proper and secure.

* `ServiceGroupInterface`
    * `PUT /{ServiceGroupId}`
      <br>*URL parameters:*
        * Optionally you can use `create-in-sml=false` to not create a service group in the SML (since v5.4.0)

      *Expected body*: A `ServiceGroupType` object as specified by the SMP XSD.
      <br>*Description*: create a new service group. All endpoints must be specified - this method does not *add* new endpoints, but overwrite all existing endpoints.
      
      *Example body (Peppol style)*:
      ```xml
      <smp:ServiceGroup xmlns:smp="http://busdox.org/serviceMetadata/publishing/1.0/" xmlns:id="http://busdox.org/transport/identifiers/1.0/">
        <id:ParticipantIdentifier scheme="iso6523-actorid-upis">9876:participantid</id:ParticipantIdentifier>
        <smp:ServiceMetadataReferenceCollection/>
      </smp:ServiceGroup>
      ```
      
      *Example body (OASIS BDXR1 style)*:
      ```xml
      <smp:ServiceGroup xmlns:smp="http://docs.oasis-open.org/bdxr/ns/SMP/2016/05">
        <smp:ParticipantIdentifier scheme="iso6523-actorid-upis">9876:participantid</smp:ParticipantIdentifier>
        <smp:ServiceMetadataReferenceCollection/>
      </smp:ServiceGroup>
      ```
    * `DELETE /{ServiceGroupId}`
      <br>*URL parameters:*
        * Optionally you can use `delete-in-sml=false` to not delete a service group in the SML (since v5.4.0)

      *Expected body*: none
      <br>*Description*: Delete the whole service group with the specified service group ID. Implicitly deletes all related elements as well.
* `ServiceMetadataInterface`
    * `PUT /{ServiceGroupId}/services/{DocumentTypeId}`
      <br>*Expected body*: A `ServiceMetadataType` object as specified by the SMP XSD.
      <br>*Description*: Define the AP endpoint URL etc. for a certain participant and a certain document type.
      <br>*Note*: This will overwrite all existing processes and endpoints for this participant and document type!
      
      *Example body (Peppol style)*:
      ```xml
      <smp:ServiceMetadata xmlns:wsa="http://www.w3.org/2005/08/addressing" xmlns:smp="http://busdox.org/serviceMetadata/publishing/1.0/" xmlns:id="http://busdox.org/transport/identifiers/1.0/">
        <smp:ServiceInformation>
          <id:ParticipantIdentifier scheme="iso6523-actorid-upis">9876:participantid</id:ParticipantIdentifier>
          <id:DocumentIdentifier scheme="busdox-docid-qns">urn:oasis:names:specification:ubl:schema:xsd:Invoice-2::Invoice##urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:billing:3.0::2.1</id:DocumentIdentifier>
          <smp:ProcessList>
            <smp:Process>
              <id:ProcessIdentifier scheme="cenbii-procid-ubl">urn:fdc:peppol.eu:2017:poacc:billing:01:1.0</id:ProcessIdentifier>
              <smp:ServiceEndpointList>
                <smp:Endpoint transportProfile="peppol-transport-as4-v2_0">
                  <wsa:EndpointReference>
                    <wsa:Address>http://test.smpserver/as4</wsa:Address>
                  </wsa:EndpointReference>
                  <smp:RequireBusinessLevelSignature>false</smp:RequireBusinessLevelSignature>
                  <smp:Certificate>blacert</smp:Certificate>
                  <smp:ServiceDescription>Unit test service</smp:ServiceDescription>
                  <smp:TechnicalContactUrl>https://github.com/phax/phoss-smp</smp:TechnicalContactUrl>
                </smp:Endpoint>
              </smp:ServiceEndpointList>
            </smp:Process>
          </smp:ProcessList>
        </smp:ServiceInformation>
      </smp:ServiceMetadata>
      ```
      
      *Example body (OASIS BDXR1 style)*:
      ```xml
      <smp:ServiceMetadata xmlns:smp="http://docs.oasis-open.org/bdxr/ns/SMP/2016/05">
        <smp:ServiceInformation>
          <smp:ParticipantIdentifier scheme="iso6523-actorid-upis">9876:participantid</smp:ParticipantIdentifier>
          <smp:DocumentIdentifier scheme="busdox-docid-qns">urn:oasis:names:specification:ubl:schema:xsd:Invoice-2::Invoice##urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:billing:3.0::2.1</smp:DocumentIdentifier>
          <smp:ProcessList>
            <smp:Process>
              <smp:ProcessIdentifier scheme="cenbii-procid-ubl">urn:fdc:peppol.eu:2017:poacc:billing:01:1.0</smp:ProcessIdentifier>
              <smp:ServiceEndpointList>
                <smp:Endpoint transportProfile="peppol-transport-as4-v2_0">
                  <smp:EndpointURI>http://test.smpserver/as4</smp:EndpointURI>
                  <smp:RequireBusinessLevelSignature>false</smp:RequireBusinessLevelSignature>
                  <smp:Certificate>YmxhY2VydA==</smp:Certificate>
                  <smp:ServiceDescription>Unit test service</smp:ServiceDescription>
                  <smp:TechnicalContactUrl>https://github.com/phax/phoss-smp</smp:TechnicalContactUrl>
                </smp:Endpoint>
              </smp:ServiceEndpointList>
            </smp:Process>
          </smp:ProcessList>
        </smp:ServiceInformation>
      </smp:ServiceMetadata>
      ```
    * `DELETE /{ServiceGroupId}/services/{DocumentTypeId}`
      <br>*Expected body*: none.
      <br>*Description*: Delete all participant information for the specified document type
    * `DELETE /{ServiceGroupId}/services` (since v5.2.4)
      <br>*Expected body*: none.
      <br>*Description*: Delete all Endpoints and Redirects of the participant
* `BusinessCardInterface`
    * `PUT /businesscard/{ServiceGroupId}` (since v5.0.2)
      <br>*Expected body*: A business card in XML format as defined by the Peppol Directory Business Card XSD. See https://github.com/phax/phoss-directory/tree/master/phoss-directory-businesscard/src/main/resources/schemas - currently all 3 versions are supported.
      <br>*Description*: Create or update the business card of the specified service group
      
      *Example body*:
      ```xml
      <BusinessCard xmlns="http://www.peppol.eu/schema/pd/businesscard/20180621/">
        <ParticipantIdentifier scheme="iso6523-actorid-upis">9876:participantid</ParticipantIdentifier>
        <BusinessEntity>
          <Name language="en">Test entity</Name>
          <CountryCode>AT</CountryCode>
          <Identifier scheme="iso6523-actorid-upis">12345678912</Identifier>
        </BusinessEntity>
      </BusinessCard>
      ```
    * `DELETE /businesscard/{ServiceGroupId}` (since v5.0.2)
      <br>*Expected body*: none.
      <br>*Description*: Delete the business card of the specified service group 

## Exchange API for import and export of data

This set of REST APIs was introduced in version 6.0.0 to improve ease of data handling.

* Export Service Groups
  * `GET /exchange/export/all/xml/v1`
    <br>*Description*: Export all Service Groups to XML format v1. Requires a BasicAuth header.
    <br>*URL parameters:*
      * `include-business-cards` (type: `boolean`, default: `true` if Directory integration is enabled) - if enabled, the business cards will be part of the exported data.

  * `GET /exchange/export/byowner/{UserId}/xml/v1`
    <br>*Description*: Export all Service Groups owned by the specified user to XML format v1. Requires a BasicAuth header.
    <br>*Path parameters:*
      * `{UserId}` the login name of the user to export the data from. Must match the user name of the BasicAuth user name.

    <br>*URL parameters:*
      * `include-business-cards` (type: `boolean`, default: `true` if Directory integration is enabled) - if enabled, the business cards will be part of the exported data.

## Remote Query API

This set of REST APIs was introduced to use the SMP as a single source for all SMP matters.
It was introduced in version 5.3.0-RC2.

Note: This set of APIs always uses the same API for querying as it is configured for. So if the SMP is running in "Peppol" mode, all SMP queries will also be in "Peppol" mode. This is currently not customizable.

Note: This set of APIs always uses the same SML configuration as it is configured for. So if your SMP is configurd to use SMK, you can only query other SMK entries. This is currently not customizable.

Note: this set of APIs is disabled by default, to avoid that arbitrary users can use this API to DDOS other SMP servers. To enable these APIs, the configuration property `smp.rest.remote.queryapi.disabled` must be set to `false`.

* Query remote document types
    * `GET /smpquery/{ServiceGroupId}`
      <br>*Description*: query a list of all document types of a participant from a remote SMP
    * URL parameters:
        * `businessCard` (type: `boolean`, default: `false`) - if enabled, the business card of the service group is also queried
        * `xmlSchemaValidation` (type: `boolean`, default: `true`) - if enabled, the SMP response is validated against the underlying XML schema
* Query remote ServiceMetadata
    * `GET /smpquery/{ServiceGroupId}/{DocumentTypeId}`
    * URL parameters:
        * `xmlSchemaValidation` (type: `boolean`, default: `true`) - if enabled, the SMP response is validated against the underlying XML schema
        * `verifySignature` (type: `boolean`, default: `true`) - if enabled, the digital signature of the SMP response is validated (recommended). If this is disabled, the security is heavily degraded.
* Query remote BusinessCards
    * `GET /businesscardquery/{ServiceGroupId}`
    * URL parameters: *none*

## Security considerations

This chapter was moved to [[Security]].
