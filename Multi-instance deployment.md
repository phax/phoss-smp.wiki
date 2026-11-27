This page describes how to run several phoss SMP instances (nodes) on one shared backend, e.g. behind a load balancer for higher availability.
It was created upon [request #596](https://github.com/phax/phoss-smp/issues/596) and applies to v8.8.0 and later.

# Supported topologies

| Backend | Several writable instances | 1 writable + n [[read-only\|Read-only mode]] instances |
|---------|----------------------------|-------------------------------------------------------|
| SQL     | Yes                        | Yes                                                   |
| MongoDB | No                         | Yes                                                   |
| XML     | No                         | No                                                    |

* **SQL** - several writable instances on one database are supported.
  The database is the single source of truth: all data, users, user tokens, settings, audit items and long-running job results are stored there.
  New IDs are reserved in blocks with a conditional `UPDATE` of the `smp_settings` entry `latest-id`, so two instances never hand out the same ID (since v8.5.0, see [[Migrations]]).
  Additional [[read-only|Read-only mode]] instances may be added at any time.
* **MongoDB** - only one writable instance is supported, optionally combined with any number of [[read-only|Read-only mode]] instances.
  Reason: the reservation of new IDs is not atomic across instances, so two writable instances may create objects with identical IDs.
  Additionally the SMP settings are only read on startup, so a settings change made on one instance is not seen by the others until they are restarted.
* **XML** - all data is kept in memory and in local files, so only a single instance is possible.

# Load balancer and sticky sessions

* The REST API is stateless.
  Every request is authenticated on its own (Bearer token or Basic Auth), so REST calls can be distributed freely across all instances.
* The management GUI at `/secure` **requires sticky sessions** (session affinity, usually based on the `JSESSIONID` cookie).
  The login state, the TOTP verification, the CSRF nonce and the server side table data of the GUI are only kept in the HTTP session of one instance, and sessions are not replicated.
  Without sticky sessions users are logged out repeatedly, forms fail with "Your session has expired" and tables do not load.
* In production mode the CSS and JavaScript files of the GUI and of the public start page are merged into bundles.
  Each bundle is only known to the instance that created it - all other instances answer with HTTP 404.
  With sticky sessions this is no problem, because the browser fetches the bundles from the same instance that rendered the page.
* An alternative to sticky sessions for the GUI is to route `/secure` (and `/public`) to one dedicated instance only, and only distribute the REST API.
* Use the [[Readiness API]] at `/smp-ready` as the health check of the load balancer and `/ping` as the liveness check.

# File system and data path

With the SQL and the MongoDB backend all business data is stored in the database.
The data path (`webapp.datapath`) does **not** need to be shared between the instances, but every instance needs its own writable data path.

Files that are still written to the data path:

| Directory / file | Content | Remark |
|------------------|---------|--------|
| `servicegroup-export/` | Service Group exports created in the GUI | The list of exports is stored in the database, the file only on the instance that created it. Downloading an export from another instance fails. Either share this directory or download the export from the instance that created it (sticky sessions do that automatically). |
| `sml-sync/` | Reports of the SML synchronisation | Same as for the exports. The SML repair needs the report on the same instance. |
| `statistics/` | Statistics written on shutdown (`webapp.statistics.persist`) | Instance local |
| `internal-errors/` | Details of internal errors | Instance local |
| `resource-bundles.xml`, `resource-bundles/` | Merged CSS and JavaScript bundles | Instance local - must **not** be shared |
| `persistent_id.dat` and legacy XML files | Only read once to seed or migrate the database | Only relevant for the instance that performs the migration |

If the data path is shared nevertheless, every instance must use its own sub-directory for at least the resource bundles - so it is easier to use a separate data path per instance and to share only `servicegroup-export/` and `sml-sync/` if needed.

# Configuration

All instances can use the same `application.properties`, as long as the following conditions are met:

* `smp.backend`, the database connection (`jdbc.*` or `mongodb.connectionstring`, `mongodb.dbname`), `smp.identifiertype` and `smp.rest.type` must be identical on all instances.
* The key store (`smp.keystore.*`) and the trust store must contain the same certificates on all instances, because they sign the responses and authenticate the SMP towards the SML and the Peppol Directory.
* `smp.publicurl` must be the public URL of the load balancer, not of a single instance, so that all instances create identical URLs in their responses.
  Alternatively use `smp.publicurl.mode` with the `X-Forwarded-*` or `Forwarded` headers of the load balancer.
* `sml.smpid` and the SML configuration are the same for all instances - from the SML's point of view all instances together are one SMP.
* Nice name files (`webapp.nicename.*`) should be identical on all instances.
* `webapp.datapath` should be different per instance (see above).
* `smp.readonly = true` is only set on the read-only instances.
* `smp.totp.issuer` should be identical, so that users see the same entry in their authenticator app, independent of the instance they enrolled on.
* Optionally set `smp.security.predefined.create = false` on all but one writable instance (see "Predefined users, roles and user groups" below).

# Background jobs, callbacks and locks

phoss SMP has no cluster awareness - there is no leader election and no cross-instance locking, except for the ID reservation (SQL) and Flyway's own migration lock.
The following things happen on each instance independently:

* **Export purge job** - runs daily at 02:00 on every writable instance and deletes old export files (`smp.export.retention.days`) from its own data path, and the matching job results from the database.
  If `servicegroup-export/` is shared, several instances try to delete the same files - this is harmless and only results in warnings in the log.
* **Peppol Directory updates** - are triggered on the instance that performs the change, directly after it was stored.
  The call to the Directory is executed asynchronously in an in-memory queue of that instance.
  If the instance stops before the queue is processed, the update is lost and must be repeated manually (e.g. by pushing all Business Cards to the Directory on the Business Card page of the GUI).
* **SML calls** - are performed synchronously within the request that creates or deletes a Service Group, on the instance that received the request.
* **Bulk changes and long-running jobs** - (bulk change of endpoint URL, certificate, technical contact URL, service validity and owner; Service Group export; SML sync and repair; DNS check; push all Business Cards to the Directory) are only locked per instance.
  The "already running" indicator of the GUI only reflects the instance that serves the page, and a running job is only visible on the instance that runs it - the result is stored in the database and is visible everywhere.
  Two instances may therefore run the same kind of bulk change at the same time.
  Organisationally ensure that only one administrator runs such operations at a time.
* **Service Group import** - has no lock at all, neither per instance nor in the database.
  Do not run two imports at the same time.
* **Concurrent creation** - if the same Service Group is created at the same moment on two instances, the database rejects the second one (primary key) and the second request fails with an error.

# Caches

All caches are local to each instance and are only invalidated by changes made on the same instance.
A change made on one instance becomes visible on the others with the following maximum delay:

| Cache | Content | Max delay on other instances | Configuration |
|-------|---------|------------------------------|---------------|
| (SQL) Service Group cache | Service Groups (owner, extensions, custom properties) | 60 seconds | `jdbc.cache.sg.enabled` (enabled by default) |
| REST response cache | Signed REST API responses | `smp.rest.cache.ttl` (60 seconds by default) | `smp.rest.cache.enabled` (disabled by default). The storage can be replaced with a shared implementation via the SPI `ISMPRestResponseCacheSPI`. |
| "TOTP enabled" flag per user | Whether a user must enter a second factor | 5 minutes | - |
| SML registration | Result of reading the SMP registration from the SML | 1 hour | - |
| (MongoDB) SMP settings | All settings of *Administration > SMP Settings* | Until restart | - |
| Peppol Directory client | The client for the configured Directory host name | Until restart | - |
| Key store and trust store | Certificates and keys | Until restart or a reload in the GUI on the same instance | `smp.keystore.*`, `smp.truststore.*` |
| Nice names | Names of document types and processes | Until restart or a reload in the GUI on the same instance | `webapp.nicename.*` |

If the HTTP header `Last-Modified` is enabled (`smp.rest.cache.http.lastmodified`, since v8.9.0), the last modification of each participant is stored in the backend, so all instances send a consistent value and a cached REST response is only reused for the same last modification.
The last modification is stored in UTC, so it is independent of the configured `smp.timezone`. The clocks of all instances must be synchronised (e.g. via NTP).
All writable instances must run v8.9.0 or later, because older versions don't update the last modification.

The SMP settings of the SQL backend, users, roles, user groups, user tokens, Service Information, Redirects, Business Cards, transport profiles and participant migrations are read from the database on every access and are therefore never stale.

Security related remarks:

* A user that is deleted or disabled is immediately logged out only on the instance where the change was made.
  On the other instances an existing GUI session stays valid until it expires or the user logs out - each request still checks the roles of the user in the database.
* The brute force protection of the login counts the failed login attempts per instance.

# Starting and upgrading

**First start on an empty database:** start one instance first and wait until it is ready, then start the other instances.
The first instance creates the database schema (SQL) or the indexes (MongoDB), performs the data migrations and creates the predefined users, roles and user groups.
These steps are not protected against two instances starting at the very same moment.

**Predefined users, roles and user groups:** on every start, each writable instance with `smp.security.predefined.create = true` (the default) checks the predefined administrator user, the predefined roles and the predefined user groups:

* Each of them is only created if no object with its ID exists in the database.
  Deleting a user, role or user group in the GUI only marks it as deleted, so a deleted predefined object is not created again.
* The predefined roles are always (re-)assigned to the predefined user groups (Administrators, Config, Writable REST API).
  If such a role assignment was removed in the GUI, it is restored by the next start of any instance with this setting.
* Read-only instances never create anything, independent of this setting.

Keeping `true` on all writable instances is therefore harmless in normal operation - the instances that start after the first one find everything in place and change nothing.
Setting it to `false` on all but one writable instance has two benefits:

* Two instances starting at the very same moment on an empty database cannot race to create the same objects - the losing instance would fail to start and would need to be restarted.
* Role assignments removed on purpose are only restored when that one instance restarts.

If the users, roles and user groups are managed externally, set it to `false` on all instances.

**Upgrades:**

1. Read the [[Migrations]] page for the new version.
2. Stop all writable instances except one, or take them out of the load balancer.
3. Upgrade and start the first writable instance.
   It executes the database schema migrations (Flyway, SQL only) and the data migrations.
4. Upgrade and start the remaining writable instances.
   They find the schema up to date and do not migrate anything.
5. Upgrade the [[read-only|Read-only mode]] instances last.
   A read-only instance refuses to start if a database schema migration or a data migration is still pending, so it must never be upgraded before a writable instance.

Instances running the old version should not keep writing to a database that was already migrated by a newer version.
The [[Migrations]] page states explicitly when all instances sharing one database must be upgraded together.

# Summary for operators

* SQL: any number of writable instances plus any number of read-only instances on one database.
* MongoDB: exactly one writable instance plus any number of read-only instances.
* Sticky sessions for the GUI, or route the GUI to a single instance.
* No shared file system needed - share `servicegroup-export/` and `sml-sync/` only if exports and SML sync reports must be available on every instance.
* Same configuration on all instances, except `webapp.datapath` and `smp.readonly`.
* Accept up to 60 seconds of staleness between instances with the default configuration.
* Start and upgrade one writable instance first, read-only instances last.
