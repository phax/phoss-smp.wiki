The read-only mode was introduced in v8.8.0 upon [request #592](https://github.com/phax/phoss-smp/issues/592).

It is meant for additional SMP instances that answer public queries and share the backend (database) of a separately operated, writable SMP instance.
All data is maintained on the writable instance - the read-only instances only read it.
See [[Multi-instance deployment]] for the general aspects of running several SMP instances on one backend.

The read-only mode is enabled with the [[Configuration]] property `smp.readonly = true`.
It is only evaluated on startup - changing it requires a restart.
It is supported for the SQL and the MongoDB backend.
The XML backend keeps all data in memory, so a read-only instance would never see the changes of another instance - therefore the SMP refuses to start if the read-only mode is enabled with the XML backend.

# What is available

* The public read REST APIs, as described on the [[REST API]] page:
    * `GET /{ServiceGroupId}` and `GET /{ServiceGroupId}/services/{DocumentTypeId}` (incl. the OASIS BDXR SMP 2.0 variants)
    * `GET /complete/{ServiceGroupId}`
    * `GET /businesscard/{ServiceGroupId}`
    * `GET /{ServiceGroupId}/customproperties` and `GET /{ServiceGroupId}/customproperties/{PropertyName}` - with valid credentials the private custom properties are returned as well, so users and tokens of the shared backend are still verified for these two APIs
    * The Remote Query APIs `/smpquery/...` and `/businesscardquery/...`, if they are enabled via `smp.rest.remote.queryapi.disabled = false`
* The public start page at `/public`
* The [[Status API]] at `/smp-status/` (if enabled) - it contains the item `smp.read-only` with the value `true`
* The [[Readiness API]] at `/smp-ready` - for MongoDB it checks if the database can be read, instead of written
* `/ping`

# What is not available

* The management GUI at `/secure` and the logout at `/logout` - both answer with HTTP 404, so nobody can log in
* All writing REST APIs (`PUT`, `DELETE` and `POST`) - they are not registered at all and answer with HTTP 404 or 405, even with valid credentials
* All authenticated read REST APIs (`/list/{UserId}`, `/servicegroupids/all`, `/exchange/export/...`, `/migration/inbound` and `/migration/outbound`)
* The generic ph-oton servlets `/ajax`, `/api`, `/go`, `/user` and `/userupload` - they answer with HTTP 404

# What happens on startup

The backend is never modified by a read-only instance:

* (SQL) No database schema migrations are executed.
  Instead the SMP fails to start if the database schema is not up to date (that means if at least one Flyway migration is pending).
  So always update the writable instance first.
  If Flyway is disabled via `smp.flyway.enabled = false`, the database schema is not checked at all.
* No data migrations are executed. Instead the SMP fails to start if a required data migration was not yet executed by the writable instance.
* (MongoDB) No indexes are created
* No predefined users, roles and user groups are created
* No audit items are written to the backend - they are only logged
* No IDs are reserved in the backend
* No background jobs are scheduled and no statistics are written on shutdown

# Things to consider

* All changes must be made on the writable instance.
  The read-only instances never see a REST API or GUI call that modifies data.
* Caches of a read-only instance are only invalidated by modifications on the same instance - which never happen.
  So changes made on the writable instance become visible with a delay:
    * (SQL) The Service Group cache (`jdbc.cache.sg.enabled`, enabled by default) keeps an entry for up to 60 seconds
    * The REST response cache (`smp.rest.cache.enabled`, disabled by default) keeps an entry for `smp.rest.cache.ttl` (60 seconds by default)
* (MongoDB) A read-only instance only needs a readable server.
  Use the `readPreference` of the MongoDB connection string (e.g. `secondaryPreferred`) to read from secondary members.
* The SML and the Peppol Directory are only updated by the writable instance.
