## REST API introduction

The key element of the SMP is its predefined REST API.
See the [Peppol SMP specification](https://docs.peppol.eu/edelivery/) for details on the intention of the REST URL paths.
Only two reading REST API are specified, all others are implementation specific.

phoss SMP also supports the [Peppol Directory specification](https://docs.peppol.eu/edelivery/) for providing Business Cards.

### Modifying calls

Some of the APIs presented here require user credentials to work.
All modifying REST APIs are either using HTTP `PUT` or HTTP `DELETE` for creating/updating or for deleting elements. The bulk change APIs use HTTP `POST`.

These modifying methods require the use of HTTP **Bearer Token** or **Basic Auth** - see [below](#authorization).
Note that the Peppol SMP specification 1.4.0 mandates TLS on port 443 (see [[Security]]), so these credentials are always transmitted over a secured transport.

Note: all writing REST APIs can be disabled in the configuration file using the `smp.rest.writableapi.disabled` property (since 4.0.2). See [[Configuration]] for details. Since version 5 the writable API can also be enabled or disabled in the settings of the GUI.

Note: by default, HTTP DELETE on a non-existing entity returns HTTP 404 (Not Found).
If you prefer idempotent DELETE behavior (returning HTTP 204 instead of 404), set the configuration property `smp.rest.delete.notfound.as.ok` to `true`. See [[Configuration]] for details. (since v8.1.0)

### HTTP caching of the read-only calls (since v8.7.0)

By default all REST API responses are sent with "no caching" headers (`Cache-Control: no-cache, no-store, must-revalidate`), so that proxies and clients never reuse a response.
For the following two APIs - and only these - HTTP caching can be enabled in the configuration file (see [[Configuration]] for details):

* `GET /{ServiceGroupId}` (Service Group)
* `GET /{ServiceGroupId}/services/{DocumentTypeId}` (Service Metadata)

| Property | Effect |
|----------|--------|
| `smp.rest.cache.http.maxage` | A duration greater than zero (e.g. `60s`) adds `Cache-Control: public, max-age=N`, so that reverse proxies, CDNs and clients may reuse the response for N seconds. The default is `0s` (disabled). |
| `smp.rest.cache.http.etag` | `true` adds a strong `ETag` header (SHA-256 of the response body). A request with a matching `If-None-Match` header is answered with `304 Not Modified` and no body. If `smp.rest.cache.http.maxage` is not set, `Cache-Control: no-cache` is sent, so that clients must revalidate each time. The default is `false`. |
| `smp.rest.cache.http.lastmodified` (since v8.9.0) | `true` adds a `Last-Modified` header with the last modification of the participant (Service Group, Service Information, Endpoints and Redirects). A request with an `If-Modified-Since` header that is equal to or later than it is answered with `304 Not Modified` and no body. This is the caching defined in OASIS SMP 2.0, section 5.2.2. If `smp.rest.cache.http.maxage` is not set, `Cache-Control: no-cache` is sent, so that clients must revalidate each time. The default is `false`. |

Notes:

* All properties are independent of the in-memory response cache (`smp.rest.cache.enabled`).
* For strict compliance with OASIS SMP 2.0, which only uses `Last-Modified` and `If-Modified-Since`, only enable `smp.rest.cache.http.lastmodified`.
* A proxy keeps serving a response for up to `max-age` after the data changed, because the SMP cannot invalidate a proxy.
* All other APIs (e.g. `GET /complete/{ServiceGroupId}`, the Business Card API, the Remote Query API and all `PUT` and `DELETE` calls) as well as all error responses keep the "no caching" headers.
* `HEAD` requests (since v8.9.0) are only answered if at least one of the properties above is enabled - otherwise they are answered with HTTP 404 as before.
  They return the same status code and caching headers as the `GET` request, but no `ETag` and no `Content-Length`, because these depend on the response body (RFC 9110 section 9.3.2).
  The response body is never created and the Service Metadata is never signed - only the existence and the last modification are read from the backend, so `HEAD` is much cheaper than `GET`.
  `If-Modified-Since` is evaluated, `If-None-Match` is not.
* HTTP dates have a resolution of one second. To make sure that a second change within the same second is not missed, `Last-Modified` is only sent once the last modification lies in a past second - a request directly after a change gets a response without it.
* `Last-Modified` is never earlier than the start of the SMP instance or the last reload of the SMP key store, because these may change all responses.
* `If-Modified-Since` is ignored if the request also contains an `If-None-Match` header.
* The Service Group response contains absolute URLs. If `smp.publicurl.mode` is `x-forwarded-header` or `forwarded-header`, a matching `Vary` header is added to it.

### Authorization

#### Bearer Token [preferred] (since v6.0.7)

As HTTP Basic Auth requires to send nearly a plain text password as part of the HTTP transmission the Bearer Token is an alternative.

The Bearer Token to be used can be created in the Administration interface in the page "Administration | Security | User Tokens".
Each User Token is uniquely assigned to a user and can hence be used to execute actions on this users behalf.
The benefit of the User Token is, that it can ONLY be used for the API. The token can not be used to login to the user interface.
Each token can easily be revoked or recreated in case a token got compromised.

The HTTP header `Authorization` MUST be used with the `Bearer` scheme like shown in the following example:

```
Authorization: Bearer your-token-here
```

Since v8.3.0 the scheme name is matched case-insensitively (as required by RFC 9110 section 11.1), so `bearer` and `BEARER` are accepted as well. The token value itself is always case-sensitive.

#### Basic Auth [old-style]

To send an HTTP Basic Auth you must provide an HTTP header called 
`Authorization` with a value like created by the following pseudo code:

```java
"Basic " + Base64.encode (email + ":" + password)
```

Please see the page on [[Security]] how to handle BasicAuth in a proper and secure way.

## Service Group IDs API

* `GET /servicegroupids/all` (since v8.1.0)
  <br>*Description*: Get a list of all participant identifier strings registered on this SMP. Returns a lightweight XML response containing only the IDs, not the full service group details.
  <br>*Authentication*: this function requires Authentication

  *Example response*:
  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <servicegroupids count="2">
    <servicegroupid>iso6523-actorid-upis::0007:5412345678901</servicegroupid>
    <servicegroupid>iso6523-actorid-upis::9915:test</servicegroupid>
  </servicegroupids>
  ```

## Service Group API

* `GET /{ServiceGroupId}` or `GET /bdxr-smp-2/{ServiceGroupId}` (only when using the REST Type `bdxr2`)
  <br>*Description*: Get a list of all document types supported by this particular Service Group. This is one of the **mandatory API**s.
  <br>*Caching*: optional HTTP caching headers (`Cache-Control`, `ETag`, `Last-Modified`), see [above](#http-caching-of-the-read-only-calls-since-v870) (since v8.7.0)
  <br>*Authentication*: none
* `GET /complete/{ServiceGroupId}`
  <br>*Description*: Get a list of all document types and endpoints supported by this particular Service Group.
  <br>*Authentication*: none
* `PUT /{ServiceGroupId}`
  <br>*URL parameters*:
    * Optionally you can use `create-in-sml=false` to not create a service group in the SML (since v5.4.0)

  *Expected body*: A `ServiceGroupType` object as specified by the SMP XSD.
  <br>*Description*: create a new service group. **All endpoints** must be specified - this method does not *add* new endpoints, but overwrite all existing endpoints.
  <br>*Authentication*: this function requires Authentication
  
  *Example body (Peppol style)*:
  ```xml
  <smp:ServiceGroup xmlns:smp="http://busdox.org/serviceMetadata/publishing/1.0/" xmlns:id="http://busdox.org/transport/identifiers/1.0/">
    <id:ParticipantIdentifier scheme="iso6523-actorid-upis">9876:participantid</id:ParticipantIdentifier>
    <smp:ServiceMetadataReferenceCollection/>
  </smp:ServiceGroup>
  ```
  
  *Example body (OASIS BDXR SMP v1 style)*:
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
  <br>*Authentication*: this function requires Authentication

## Service Metadata API

* `GET /{ServiceGroupId}/services/{DocumentTypeId}` or `GET /bdxr-smp-2/{ServiceGroupId}/services/{DocumentTypeId}` (only when using the REST Type `bdxr2`)
  <br>*Description*: Get a list of all endpoints supported by this particular Service Group for the provided document type ID. This is one of the **mandatory API**s.
is implemented in the `com.helger.phoss.smp.rest.APIExecutorServiceMetadata*` classes. The signature is added directly inside the respective methods.
  <br>*Caching*: optional HTTP caching headers (`Cache-Control`, `ETag`, `Last-Modified`), see [above](#http-caching-of-the-read-only-calls-since-v870) (since v8.7.0)
  <br>*Authentication*: none
* `PUT /{ServiceGroupId}/services/{DocumentTypeId}`
  <br>*Expected body*: A `ServiceMetadataType` object as specified by the SMP XSD.
  <br>*Description*: Define the AP endpoint URL etc. for a certain participant and a certain document type.
  <br>*Note*: This will overwrite all existing processes and endpoints for this participant and document type!
  <br>*Authentication*: this function requires Authentication
  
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
  
  *Example body (OASIS BDXR SMP v1 style)*:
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
* `PUT /{ServiceGroupId}/services/{DocumentTypeId}/{ProcessId}` (since v8.5.0)
  <br>*Expected body*: A single `Endpoint` element, in the flavour of the configured REST Type (see the example bodies below).
  <br>*Path parameters:*
    * `{ProcessId}` the fully qualified Process Identifier (scheme and value) the Endpoint belongs to, encoded the same way as `{DocumentTypeId}`.

  *Description*: Add a single Endpoint to the referenced Process. In contrast to `PUT /{ServiceGroupId}/services/{DocumentTypeId}` this does **not** overwrite the existing Processes and Endpoints - all of them are kept and the provided Endpoint is added to them. This avoids the need to read-modify-`PUT` the whole Service Metadata just to add one Endpoint. If the Service Metadata or the Process does not exist yet, they are created on the fly, so a Document Type can be built up Endpoint by Endpoint. Redirects are not touched by this call.
  <br>*Note*: The Peppol SMP and the OASIS BDXR SMP v1 XSD declare no global `Endpoint` element, so for these two REST Types the body cannot be validated against a schema - the name of the root element is checked, but unexpected child elements are only logged and are otherwise ignored. The OASIS BDXR SMP v2 Aggregate Components XSD does declare a global `Endpoint` element, so there the body is validated against the schema as usual.
  <br>*Authentication*: this function requires Authentication
  <br>*Error codes*:
    * `400` if the Service Group ID, Document Type ID or Process ID is invalid, if the body is no parseable `Endpoint`, if the Transport Profile is missing, or if another Endpoint of the same Transport Profile has a validity period overlapping the one of the provided Endpoint
    * `404` if the Service Group does not exist

  *Example body (Peppol style)*:
  ```xml
  <smp:Endpoint xmlns:wsa="http://www.w3.org/2005/08/addressing" xmlns:smp="http://busdox.org/serviceMetadata/publishing/1.0/" transportProfile="peppol-transport-as4-v2_0">
    <wsa:EndpointReference>
      <wsa:Address>http://test.smpserver/as4</wsa:Address>
    </wsa:EndpointReference>
    <smp:RequireBusinessLevelSignature>false</smp:RequireBusinessLevelSignature>
    <smp:Certificate>blacert</smp:Certificate>
    <smp:ServiceDescription>Unit test service</smp:ServiceDescription>
    <smp:TechnicalContactUrl>https://github.com/phax/phoss-smp</smp:TechnicalContactUrl>
  </smp:Endpoint>
  ```

  *Example body (OASIS BDXR SMP v1 style)*:
  ```xml
  <smp:Endpoint xmlns:smp="http://docs.oasis-open.org/bdxr/ns/SMP/2016/05" transportProfile="bdxr-transport-ebms3-as4-v1p0">
    <smp:EndpointURI>http://test.smpserver/as4</smp:EndpointURI>
    <smp:RequireBusinessLevelSignature>false</smp:RequireBusinessLevelSignature>
    <smp:Certificate>YmxhY2VydA==</smp:Certificate>
    <smp:ServiceDescription>Unit test service</smp:ServiceDescription>
    <smp:TechnicalContactUrl>https://github.com/phax/phoss-smp</smp:TechnicalContactUrl>
  </smp:Endpoint>
  ```

  *Example body (OASIS BDXR SMP v2 style)*:
  ```xml
  <sma:Endpoint xmlns:sma="http://docs.oasis-open.org/bdxr/ns/SMP/2/AggregateComponents" xmlns:smb="http://docs.oasis-open.org/bdxr/ns/SMP/2/BasicComponents">
    <smb:TransportProfileID>bdxr-transport-ebms3-as4-v1p0</smb:TransportProfileID>
    <smb:Description>Unit test service</smb:Description>
    <smb:AddressURI>http://test.smpserver/as4</smb:AddressURI>
  </sma:Endpoint>
  ```
* `DELETE /{ServiceGroupId}/services/{DocumentTypeId}`
  <br>*Expected body*: none.
  <br>*Description*: Delete all participant information for the specified document type
  <br>*Authentication*: this function requires Authentication
* `DELETE /{ServiceGroupId}/services` (since v5.2.4)
  <br>*Expected body*: none.
  <br>*Description*: Delete all Endpoints and Redirects of the participant
  <br>*Authentication*: this function requires Authentication
* `DELETE /{ServiceGroupId}/services/{DocumentTypeId}/{ProcessId}` (since v8.1.8)
  <br>*Expected body*: none.
  <br>*Path parameters:*
    * `{ProcessId}` the fully qualified Process Identifier (scheme and value) to delete, encoded the same way as `{DocumentTypeId}`.

  *Description*: Delete a single Process (with all its Endpoints) from the Service Metadata of the specified participant and document type. In contrast to `DELETE /{ServiceGroupId}/services/{DocumentTypeId}` this does not remove the whole Service Metadata but only the one referenced Process, so the remaining Processes are kept. This avoids the need to read-modify-`PUT` the whole Service Metadata just to remove one Process. Redirects are not touched by this call.
  <br>*Authentication*: this function requires Authentication
  <br>*Error codes*:
    * `400` if the Service Group ID, Document Type ID or Process ID is invalid
    * `404` if the Service Group, the Service Metadata (Document Type) or the Process does not exist

## Business Card API - basis for Peppol Directory

* `GET /businesscard/{ServiceGroupId}`
  <br>*Description*: Get the Business Card associated to the provided service group. This is one of the **mandatory API**s.
  <br>*Authentication*: none
  
* `PUT /businesscard/{ServiceGroupId}` (since v5.0.2)
  <br>*Expected body*: A business card in XML format as defined by the Peppol Directory Business Card XSD. See https://docs.peppol.eu/edelivery/ or https://github.com/phax/peppol-commons/tree/master/peppol-directory-businesscard/src/main/resources/schemas - currently all 3 versions are supported.
  <br>*Description*: Create or update the business card of the specified service group
  <br>*Authentication*: this function requires Authentication
  
  *Example body* (incomplete):
  ```xml
  <BusinessCard xmlns="http://www.peppol.eu/schema/pd/businesscard/20180621/">
    <ParticipantIdentifier scheme="iso6523-actorid-upis">9876:participantid</ParticipantIdentifier>
    <BusinessEntity>
      <Name language="en">Test entity name</Name>
      <CountryCode>AT</CountryCode>
      <Identifier scheme="VAT">ATU12345678</Identifier>
    </BusinessEntity>
  </BusinessCard>
  ```
* `DELETE /businesscard/{ServiceGroupId}` (since v5.0.2)
  <br>*Expected body*: none.
  <br>*Description*: Delete the business card of the specified service group 
  <br>*Authentication*: this function requires Authentication
* `POST /businesscard/{ServiceGroupId}/push` (since v7.1.5)
  <br>*Expected body*: none.
  <br>*Description*: explicitly push a business card to the configured Directory 
  <br>*Authentication*: this function requires Authentication
  <br>*Error codes*:
    * `412` if the Directory integration is disabled or the Directory client cannot be created because of an incomplete or invalid configuration (since v8.7.1)

## Custom Properties API (since v8.1.0)

Custom Properties allow attaching arbitrary key-value metadata to Service Groups.
Properties can be either *public* (visible without authentication) or *private* (visible only to the authenticated owner).

Property names must be 1-256 characters long and may only contain alphanumeric characters, dots, hyphens, and underscores (`[a-zA-Z0-9.\-_]`).
Property values may be 0-256 characters long but must not contain newline characters (`\r`, `\n`) or the null character (`\0`).

* `GET /{ServiceGroupId}/customproperties`
  <br>*Description*: Get all custom properties of the specified Service Group. If the caller is authenticated as the owner, all properties (public and private) are returned. If the caller is unauthenticated, only public properties are returned.
  <br>*Authentication*: optional - determines visibility of private properties
  <br>*Output*: XML representation of the custom property list, even if it is empty
  <br>*Error codes*:
    * `400` if the Service Group ID is invalid
    * `404` if the Service Group ID does not exist

  *Example response*:
  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <customproperties>
    <customproperty type="public" name="website" value="https://example.org"/>
    <customproperty type="private" name="internal-note" value="Test participant"/>
  </customproperties>
  ```

* `GET /{ServiceGroupId}/customproperties/{PropertyName}`
  <br>*Description*: Get the value of a single custom property by name. Same authentication/visibility rules as the list endpoint.
  <br>*Authentication*: optional - determines visibility of private properties
  <br>*Output*: Plain text value of the property
  <br>*Error codes*:
    * `400` if the Service Group ID is invalid
    * `404` if the Service Group ID does not exist
    * `400` if the Property Name is invalid
    * `404` if the Property does not exist or is not visible to the caller

* `PUT /{ServiceGroupId}/customproperties`
  <br>*Expected body*: An XML document containing the custom properties to set (same format as the GET response).
  <br>*Description*: Replace all custom properties of the specified Service Group with the provided list. The caller must be the owner of the Service Group.
  <br>*Authentication*: this function requires Authentication
  <br>*Output*: HTTP 204 No Content on success
  <br>*Error codes*:
    * `400` if the Service Group ID is invalid
    * `404` if the Service Group ID does not exist
    * `400` if the provided XML could not be parsed

  *Example body*:
  ```xml
  <customproperties>
    <customproperty type="public" name="website" value="https://example.org"/>
    <customproperty type="private" name="internal-note" value="Test participant"/>
  </customproperties>
  ```

* `PUT /{ServiceGroupId}/customproperties/{PropertyType}/{PropertyName}`
  <br>*Expected body*: The property value as plain UTF-8 text.
  <br>*Path parameters:*
    * `{PropertyType}` the type of the property: `public` for public or `private` for private (case sensitive).
    * `{PropertyName}` the name of the property to set

  *Description*: Set a single custom property. If a property with the same name already exists, it is replaced. The caller must be the owner of the Service Group.
  <br>*Authentication*: this function requires Authentication
  <br>*Output*: HTTP 204 No Content on success
  <br>*Error codes*:
    * `400` if the Service Group ID is invalid
    * `404` if the Service Group ID does not exist
    * `400` if the Property Type is invalid
    * `400` if the Property Name is invalid
    * `400` if the Property Value is invalid

* `DELETE /{ServiceGroupId}/customproperties`
  <br>*Expected body*: none.
  <br>*Description*: Delete all custom properties of the specified Service Group. The caller must be the owner of the Service Group.
  <br>*Authentication*: this function requires Authentication
  <br>*Output*: Plain text number of deleted properties
  <br>*Error codes*:
    * `400` if the Service Group ID is invalid
    * `404` if the Service Group ID does not exist

* `DELETE /{ServiceGroupId}/customproperties/{PropertyName}`
  <br>*Expected body*: none.
  <br>*Description*: Delete a single custom property by name. The caller must be the owner of the Service Group.
  <br>*Authentication*: this function requires Authentication
  <br>*Output*: HTTP 204 No Content on success
  <br>*Error codes*:
    * `400` if the Service Group ID is invalid
    * `404` if the Service Group ID does not exist
    * `400` if the Property Name is invalid
    * `404` if the Property does not exist

## Migration API - migrating participants from and to the SMP

This set of REST APIs was introduced in v5.6.0 to ease migrations.

* `GET /migration/outbound` and `GET /migration/inbound`
  <br>*Description*: List the outbound (migrating from this SMP to another one) respectively inbound (migrating from another SMP to this one) participant migrations (since v8.6.2).
  <br>*URL parameters:*
    * `state` (type: `string`, optional) - only return migrations in this state. Allowed values are `inprogress`, `cancelled` and `migrated`. If omitted, all states are returned.

  *Authentication*: this function requires Authentication
  <br>*Output*: specific XML containing the list of migrations. Note: the migration key is part of the response.
  <br>Example XML message:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<migrationList direction="outbound" state="inprogress" count="1">
    <migration id="..." state="inprogress">
        <participantID>iso6523-actorid-upis::0000:demo</participantID>
        <initiationDateTime>2026-10-01T10:15:30</initiationDateTime>
        <migrationKey>abcdef123456</migrationKey>
    </migration>
</migrationList>
```
  *Error codes*:
    * `400` if the `state` parameter has an invalid value
    * `403` if the authentication header is missing or ill-formed

* `PUT /migration/outbound/start/{ServiceGroupId}`
  <br>*Description*: Start the outbound migration of the provided Service Group ID. If an outbound migration is already in progress, the call is rejected with `400`, unless `renew=true` is provided (since v8.7.1).
  <br>*Authentication*: this function requires Authentication
  <br>*Query parameters*:
    * `renew` (type: `boolean`, optional, default `false`) - if `true` and an outbound migration of this Service Group is in progress, a new migration key is created at the SML and replaces the existing migration record. The previous migration key becomes invalid, also if it was already handed over to the target SMP.
  <br>*Output*: specific XML containing success and the created migration key. In case of error, an HTTP status error code is returned.
  <br>Example success XML message:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<migrationOutboundResponse success="true">
    <participantID>iso6523-actorid-upis::0000:demo</participantID>
    <migrationKey>abcdef123456</migrationKey>
</migrationOutboundResponse>
```

* `PUT /migration/outbound/cancel/{ServiceGroupId}`
  <br>*Description*: Cancel the outbound migration of the provided Migration ID - one of the results of the "start" call. Cancel aborts the migration. See ".../finalize/..." for the successful finish.
  Since v8.8.0 the prepared migration is also removed from the SML, so that the migration key becomes invalid. This requires an enabled SML connection (HTTP 412 otherwise). If the SML call fails, the migration stays in progress and an error is returned. Cancelling in the SML requires DomiSML 5.1 or later.
  **Note:** as of December 2026 the Peppol production SML does not support this yet, so the call fails there. Use `PUT /migration/outbound/start/{ServiceGroupId}?renew=true` instead to invalidate the migration key - the migration stays in progress. See [SML notes](SML-notes#cancelling-a-participant-migration).
  <br>*Authentication*: this function requires Authentication
  <br>*Output*: none
  
* `PUT /migration/outbound/finalize/{ServiceGroupId}`
  <br>*Description*: Finalize the outbound migration of the provided Migration ID - one of the results of the "start" call. Successfully finishes the migration. This API will delete the Service Group on this SMP. See ".../cancel/..." for the unsuccessful abortion.
  <br>*Authentication*: this function requires Authentication
  <br>*Output*: none
  
* `PUT /migration/inbound/{ServiceGroupId}/{MigrationKey}`
  <br>*Description*: Perform the inbound migration of the provided Service Group ID using the provided Migration Key (mind the correct masking of the value). This will perform the migration in the SMK/SML, create the Service Group in the SMP and remember the migration details. This step takes over the responsibility for the Service Group and the DNS change has been done.
  <br>*Self-migration* (since v8.7.0): if the Service Group already exists on this SMP and an outbound migration for it is in progress, the existing Service Group (including its registrations and Business Card) is kept, the inbound migration is stored and the outbound migration is set to "migrated". This is the way to close an outbound migration at the SML without deleting the Service Group. In all other cases, an existing Service Group results in HTTP 400.
  <br>*Authentication*: this function requires Authentication
  <br>*Output*: `migrationInboundResponse` XML with the boolean attributes `success`, `serviceGroupCreated` (`false` for a self-migration, because the Service Group is kept), `migrationCreated` and - for a self-migration only - `outboundMigrationFinalized`. If the SML call succeeded but a later local step failed, the HTTP status is still 200 and `success` is `false` - the attributes show which step failed and the logs contain the details.
  
* `PUT /migration/inbound`
  <br>*Description*: Perform the inbound migration of the provided Service Group ID using the provided Migration Key (mind the correct masking of the value). This will perform the migration in the SMK/SML, create the Service Group in the SMP and remember the migration details. This step takes over the responsibility for the Service Group and the DNS change has been done.
  <br>This function is specifically designed to ease the migration from phoss SMP to phoss SMP.
  <br>The self-migration case (since v8.7.0) works as described for `PUT /migration/inbound/{ServiceGroupId}/{MigrationKey}`.
  <br>*Body*: the XML layout as created from `/migration/outbound/start/` 
  <br>*Authentication*: this function requires Authentication
  <br>*Output*: same as for `PUT /migration/inbound/{ServiceGroupId}/{MigrationKey}`

## Exchange API - import and export of data

This set of REST APIs was introduced in v5.6.0 to improve ease of data handling.

Note: since v8.3.0 only a single Service Group export may run at a time, because exporting all Service Groups of a large SMP is memory intensive. This applies to `GET /exchange/export/all/xml/v1`, to `GET /exchange/export/byowner/{UserId}/xml/v1` and to the "Export" page of the management UI. The export of a single Service Group and the outbound migration export are not affected.

* Export Service Groups
  * `GET /exchange/export/all/xml/v1`
    <br>*Description*: Export all Service Groups to XML format v1.
    <br>*URL parameters:*
      * `include-business-cards` (type: `boolean`, default: `true` if Directory integration is enabled) - if enabled, the business cards will be part of the exported data.
    
    *Authentication*: this function requires Authentication
    <br>*Output*: SMP export XML
    <br>*Error codes*:
      * `403` if the authentication header is missing or ill-formed
      * `503` if another Service Group export is currently running (since v8.3.0). The response contains a `Retry-After` HTTP header.

  * `GET /exchange/export/byowner/{UserId}/xml/v1`
    <br>*Description*: Export all Service Groups owned by the specified user to XML format v1.
    <br>*Path parameters:*
      * `{UserId}` the login name of the user to export the data from. Must match the user name of the Authentication user name.

    *URL parameters:*
      * `include-business-cards` (type: `boolean`, default: `true` if Directory integration is enabled) - if enabled, the business cards will be part of the exported data.

    *Authentication*: this function requires Authentication.
    <br>*Output*: SMP export XML
    <br>*Error codes*:
      * `403` if the authentication header is missing or ill-formed
      * `403` if `{UserId}` does not match the user from authentication
      * `503` if another Service Group export is currently running (since v8.3.0). The response contains a `Retry-After` HTTP header.

  * `GET /exchange/export/specific/{ServiceGroupId}/xml/v1`
    <br>*Description*: Export the specific Service Group to XML format v1.
    <br>*Path parameters:*
      * `{ServiceGroupId}` the fully qualified identifier of the Service Group to export.

    *URL parameters:*
      * `include-business-cards` (type: `boolean`, default: `true` if Directory integration is enabled) - if enabled, the business cards will be part of the exported data.

    *Authentication*: this function requires Authentication.
    <br>*Output*: SMP export XML
    <br>*Error codes*:
      * `400` if `{ServiceGroupId}` is in an invalid format
      * `403` if the authentication header is missing or ill-formed
      * `404` if no such Service Group is contained

  * `GET /exchange/export/outboundmigip/xml/v1`
    <br>*Description*: Export all Service Groups that are part of an running outbound migration with state "in progress" to XML format v1.
    <br>*URL parameters:*
      * `include-business-cards` (type: `boolean`, default: `true` if Directory integration is enabled) - if enabled, the business cards will be part of the exported data.
    
    *Authentication*: this function requires Authentication
    <br>*Output*: SMP export XML
    <br>*Error codes*:
      * `403` if the authentication header is missing or ill-formed

  * `PUT /exchange/import/xml/v1/{UserId}`
    <br>*Expected body*: The output of a previous SMP data export in XML format v1.
    <br>*Description*: Import all Service Groups and Business cards contained in the provided XML format v1.
    <br>*Path parameters:*
      * `{UserId}` the login name of the user that becomes the owner of the new records. May differ from the one used in Authentication.

    *URL parameters:*
      * `overwrite-existing` (type: `boolean`, default: `false`) - if enabled, all Service Groups already existing in the SMP will be overwritten. Service Group overwriting means, deletion of the old Service Group and creation of a new one.
      * `dry-run` (type: `boolean`, default: `false`) - if enabled, the provided data is only analyzed and the actions that would be performed are reported, without changing anything. Since v8.6.1.

    *Authentication*: this function requires Authentication
    <br>*Output*: the action log of the import. The format follows the `Accept` header of the request: `application/json` results in JSON, everything else (including no `Accept` header, `*/*` and unsupported values) results in XML, which is the default and the fallback. If the `Accept` header lists both formats, the one with the higher quality value is used, and XML on a tie. An unsupported `Accept` header never results in an HTTP 406, because the import was already executed when the response is built. Since v8.6.1.
    <br>*Error codes*:
      * `400` if `{UserId}` refers to an unknown or deleted user
      * `400` if the provided data cannot be read as XML
      * `400` if the provided XML format uses the wrong version
      * `403` if the authentication header is missing or ill-formed
      * `412` if the writable REST API is disabled

## Endpoint Bulk Change API (since v8.7.0)

This set of REST APIs offers the same functionality as the *Bulk change URL*, *Bulk change technical contact URL*, *Bulk change service validity* and *Bulk change certificate* pages of the management UI.
The `Content-Type` of the request must be `application/json`.

Common behaviour:
* The URL parameter `wait` (type: `boolean`, default: `false`) selects the execution mode.
  If `true`, the call returns after all endpoints were changed (HTTP 200). If `false`, the change runs in the background and the call returns immediately (HTTP 202).
* Only a single bulk change of each kind (URL, technical contact URL, service validity, certificate) may run at a time. The lock is shared with the management UI.
* The REST response cache is invalidated if at least one endpoint was changed.

* `POST /endpoints/url/bulk-change`
  <br>*Description*: Replace the endpoint URL `oldURL` with `newURL` in all matching endpoints.
  <br>*Body*: JSON object with the fields
    * `oldURL` (mandatory) - the URL to be replaced. Must be a valid URL.
    * `newURL` (mandatory) - the new URL. Must be a valid URL and different from `oldURL`.
    * `serviceGroupID` (optional) - if provided, only the endpoints of this Service Group are changed. Otherwise the endpoints of all Service Groups are changed.

  *Authentication*: this function requires Authentication
  <br>*Output*: with `wait=true`: `{"status":"completed","endpointsChanged":3}`; with `wait=false`: `{"status":"accepted"}`
  <br>*Error codes*:
    * `400` if the body is missing or no JSON object, a field is missing or invalid, both URLs are identical or `serviceGroupID` is not a valid identifier
    * `403` if the authentication header is missing or ill-formed
    * `404` if the provided `serviceGroupID` does not exist
    * `412` if the writable REST API is disabled
    * `503` if another bulk change of the endpoint URL is already running

* `POST /endpoints/technicalcontacturl/bulk-change`
  <br>*Description*: Replace the endpoint technical contact URL `oldURL` with `newURL` in all matching endpoints.
  <br>*Body*: JSON object with the fields
    * `oldURL` (mandatory) - the technical contact value to be replaced. Compared as a plain string.
    * `newURL` (mandatory) - the new technical contact value. Must be different from `oldURL`.
    * `serviceGroupID` (optional) - if provided, only the endpoints of this Service Group are changed. Otherwise the endpoints of all Service Groups are changed.

  *Authentication*: this function requires Authentication
  <br>*Output*: with `wait=true`: `{"status":"completed","endpointsChanged":3}`; with `wait=false`: `{"status":"accepted"}`
  <br>*Error codes*: same as for `POST /endpoints/url/bulk-change`, except that `503` is returned if another bulk change of the technical contact URL is already running

* `POST /endpoints/servicevalidity/bulk-change`
  <br>*Description*: Change the service activation date ("Not before") and/or the service expiration date ("Not after") of all endpoints of a document type. The dates are handled like in the endpoint edit page of the management UI, so only the date (no time) is provided.
  <br>*Body*: JSON object with the fields
    * `documentTypeID` (mandatory) - the document type ID (e.g. `busdox-docid-qns::urn:...`) that selects the endpoints. All processes of all Service Groups are affected.
    * `serviceGroupID` (optional) - if provided, only the endpoints of this Service Group are changed. Otherwise the endpoints of all Service Groups are changed.
    * `serviceActivationDate` (optional) - date in the format `yyyy-MM-dd`. If the field is missing, the activation date is kept. If the field is `null` or empty, the activation date is removed.
    * `serviceExpirationDate` (optional) - date in the format `yyyy-MM-dd`. If the field is missing, the expiration date is kept. If the field is `null` or empty, the expiration date is removed.

  At least one of the two date fields must be present. If both dates are set, the activation date must not be after the expiration date.
  <br>Note: in contrast to the endpoint edit page, the bulk change does not check that the validity periods of endpoints with the same Service Group, document type, process and transport profile stay free of overlaps.
  <br>*Authentication*: this function requires Authentication
  <br>*Output*: with `wait=true`: `{"status":"completed","endpointsChanged":3}`; with `wait=false`: `{"status":"accepted"}`. `endpointsChanged` is the number of selected endpoints, also if the new value equals the old one.
  <br>*Error codes*:
    * `400` if the body is missing or no JSON object, `documentTypeID` is missing or invalid, `serviceGroupID` is invalid, no date field is present, a date cannot be parsed or the activation date is after the expiration date
    * `403` if the authentication header is missing or ill-formed
    * `404` if the provided `serviceGroupID` does not exist
    * `412` if the writable REST API is disabled
    * `503` if another bulk change of the service validity is already running

* `POST /endpoints/certificate/bulk-change`
  <br>*Description*: Replace the endpoint certificate `oldCertificate` with `newCertificate` in all matching endpoints of all Service Groups.
  <br>*Body*: JSON object with the fields
    * `oldCertificate` (mandatory) - the PEM encoded certificate to be replaced. Whitespace and the PEM header and footer lines are ignored when comparing.
    * `newCertificate` (mandatory) - the PEM encoded new certificate. Must be different from `oldCertificate`.

  *Authentication*: this function requires Authentication
  <br>*Output*: with `wait=true`: `{"status":"completed","endpointsChanged":3}`; with `wait=false`: `{"status":"accepted"}`
  <br>*Error codes*:
    * `400` if the body is missing or no JSON object, a certificate is missing or cannot be parsed, or both certificates are identical
    * `403` if the authentication header is missing or ill-formed
    * `412` if the writable REST API is disabled
    * `503` if another bulk change of the endpoint certificate is already running

## Remote Query API

This set of REST APIs was introduced to use the SMP as a single source for all SMP matters.
It was introduced in version 5.3.0-RC2.

Note: This set of APIs always uses the same API for querying as it is configured for. So if the SMP is running in "Peppol" mode, all SMP queries will also be in "Peppol" mode. This is currently not customizable.

Note: This set of APIs always uses the same SML configuration as it is configured for. So if your SMP is configured to use SMK, you can only query other SMK entries. This is currently not customizable.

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
