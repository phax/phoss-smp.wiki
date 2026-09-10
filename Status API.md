The status API was introduced in v5.0.6 upon [request #73](https://github.com/phax/peppol-smp-server/issues/73).
It adds the relative URL `/smp-status/` to the SMP server to query certain configuration settings.
It MUST be accessed with HTTP GET and the trailing slash is important.
The optional URL parameter `disable-long-running` of type boolean (since v5.4.0) can be used to explicitly disable the execution of all long running actions in the status determination (such as the database connection status).
The response is a UTF-8 encoded JSON document with MIME type `application/json`.

**Note:** the status API is meant for diagnostics and it always answers HTTP 200 - also if a backend specific check like `smp.sql.db.connection-possible` reports an unusable dependency. To let an orchestrator decide whether the SMP may receive traffic, use the [[Readiness API]] at `/smp-ready` instead.

The status API can be disabled via the [[Configuration]] parameter `smp.status.enabled`.
If it is disabled, still a JSON is returned but with the constant output `{ "status.enabled": false }`. 

The SQL specific elements of the status API can be disabled via the [[Configuration]] parameter `smp.status.sql.enabled`.

## Example output

Here's example output from a development configuration:

```json
{
    "status.datetime": "2019-01-01T18:55:22.933Z",
    "version.smp": "5.1.0-SNAPSHOT",
    "build.timestamp": "2019-01-01T16:48:31+0000",
    "version.java": "1.8.0_152",
    "global.debug": true,
    "global.production": false,
    "smp.backend": "xml",
    "smp.mode": "test",
    "smp.resttype": "peppol",
    "smp.identifiertype": "simple",
    "smp.id": "TEST-SMP-ID1",
    "smp.writable-rest-api.enabled": true,
    "smp.publicurl": "http://smp.example.org",
    "smp.forceroot": true,
    "smp.sml.enabled": false,
    "smp.sml.needed": true,
    "smp.sml.url": "https://acc.edelivery.tech.ec.europa.eu/edelivery-sml/manageparticipantidentifier",
    "smp.pd.enabled": true,
    "smp.pd.needed": true,
    "smp.pd.auto-update": true,
    "smp.pd.hostname": "https://directory.peppol.eu",
    "smp.certificate.configuration-valid": true,
    "smp.certificate.issuer": "CN=PEPPOL SERVICE METADATA PUBLISHER TEST CA,OU=FOR TEST PURPOSES ONLY,O=NATIONAL IT AND TELECOM AGENCY,C=DK",
    "smp.certificate.subject": "CN=SMP_2000000309,O=Bundesrechenzentrum GmbH,C=AT",
    "smp.certificate.expired": false,
    "proxy.http.configured": false,
    "proxy.https.configured": false,
    "proxy.username.configured": false
}
```

## Core properties added after the example above

The example output above stems from an old development version and does not contain all items that are
emitted today. Recently added items are:

* **`smp.totp.enabled`** (since v8.4.3) - `true` if the two-factor authentication (TOTP) of the management GUI is enabled via the [[Configuration]] property `smp.totp.enabled`, `false` if it is disabled (which is the default). See the [[Security]] page for details.

## MongoDB backend specific properties

Currently no such properties exist

## SQL backend specific properties

* **`smp.sql.target-database`** (since 5.3.0-RC5) - the configured database system (MySQL, PostgreSQL, ...)
* **`smp.sql.db.connection-possible`** (since 5.4.0) - `true` if the database connection can currently be established, `false` if not.
  Since v8.4.0 the received connection is additionally validated, so that a database that became unusable after the connection was put into the pool is detected as well - the connection pool itself hands out pooled connections unvalidated, as long as `jdbc.pooling.test-on-borrow` is disabled (which is the default)

## XML backend specific properties

Currently no such properties exist

