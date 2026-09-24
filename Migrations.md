Note: all upgrades from one micro version to another micro version (as in `5.7.1` &rarr; `5.7.2`), using the same major and minor version (`5.7` in the previous example), should be "drop-in replacements", except noted otherwise.

# Upgrade from 8.3 to 8.4

## General

* Since v8.5.0 the configuration property `webapp.security.login.errordetails` defaults to `false` instead of `true`, so that a failed login in the management GUI no longer reveals whether a specific user exists.
  If you rely on the details - e.g. on a development installation - set the property to `true` explicitly.
  The detailed reason is still written to the audit log.
  See the [Security](Security) page for details.

## SQL backend

* The new database migration `V36` is applied automatically at startup. It changes the columns `creationuserid`, `lastmoduserid` and `deleteuserid` of the tables `smp_secrole`, `smp_secuser`, `smp_secusergroup` and `smp_secusertoken` as well as the column `userid` of the table `smp_audit` from `varchar(20)` to `varchar(45)`, for MySQL, PostgreSQL, Oracle, DB2 and SQL Server.
  All user IDs are limited to 45 characters that way, matching the `id` columns of the security tables, which were `varchar(45)` from the beginning.
  Only the length of the columns is changed - no column is added, removed or renamed, and the nullability stays as it was, so existing data is preserved and no application change is required.
  If you apply the migrations manually, or if the JDBC user has no DDL permissions, make sure that `V36` is applied before starting.
  Note for DB2: all columns of a table are changed in a single `ALTER TABLE` statement, and every changed table is reorganized afterwards via `SYSPROC.ADMIN_CMD('REORG TABLE ...')`, because DB2 puts a table into reorg pending state after such a change.
* Since v8.4.3 the new database migration `V37` is applied automatically at startup. It creates the new table `smp_sectotp`, which holds the two-factor authentication (TOTP) enrollments of the management GUI users, for MySQL, PostgreSQL, Oracle, DB2 and SQL Server.
  Only a new table is created - no existing table is touched - so nothing needs to be migrated and no reorganization is required.
  The table stays empty as long as the feature is not enabled via `smp.totp.enabled` and no user enrolled, and it is created independent of that property.
  If you apply the migrations manually, or if the JDBC user has no DDL permissions, make sure that `V37` is applied before starting.
* Since v8.5.0 the new database migration `V38` is applied automatically at startup. It creates the indexes that were missing on the hot paths, on the tables `smp_ownership`, `smp_bce`, `smp_service_metadata_red`, `smp_endpoint`, `smp_pmigration`, `smp_audit`, `smp_secuser` and `smp_secusertoken`, for MySQL, PostgreSQL, Oracle, DB2 and SQL Server.
  Only indexes are created - no table, column or constraint is touched - so existing data is preserved and no application change is required.
  Which indexes are created depends on the dialect, because some of them exist since `V1` respectively `V8` already.
  See the [[News and noteworthy]] page for the full list.
  The indexes are created unconditionally, so if you created one of them manually on your installation, drop it before starting, because `V38` fails otherwise.
  Creating an index locks the respective table for the duration of the creation, so plan the startup accordingly if the tables `smp_audit` or `smp_endpoint` are large.
  If you apply the migrations manually, or if the JDBC user has no DDL permissions, make sure that `V38` is applied before starting.

# Upgrade from 8.2 to 8.3

The REST API paths, the data models and the identifier handling are unchanged.
The XML and the MongoDB backend need no data migration; the SQL backend runs one automatic Flyway migration (see below).

## General

* The Service Group export of the management UI ("Service Groups / Export") is now executed as a **background job** instead of being a direct download.
  Pressing "Export all Service Groups" returns immediately, and the created file is downloaded from the new page "Service Groups / Export data". The state of a running export is additionally visible on the page "Administration / Application Information / Long running jobs".
  The export files are written to the new directory `servicegroup-export` below the configured `webapp.datapath`. Make sure that this location is writable and has enough free disk space for a full export.
* New optional configuration property `smp.export.retention.days`, defaulting to `30` days. Created export files older than that - and the long running job results referring to them - are deleted again. Use `0` or a negative value to keep the files forever.
  The deletion is performed by a new scheduled job that runs once a day at 02:00, and additionally whenever a new export is started. It is the first scheduled job of phoss SMP and shows up on the page "Administration / Application Information / Scheduled Actions".
  See the [Configuration](Configuration#backend) page for details.
* **REST API behaviour change**: only a single full export may run at a time now. If one is already running, `GET /exchange/export/all/xml/v1` and `GET /exchange/export/byowner/{UserId}/xml/v1` return HTTP 503 (Service Unavailable) with a `Retry-After: 60` HTTP header instead of starting another one. Scripted clients should handle that response.
  `GET /exchange/export/specific/{ServiceGroupId}/xml/v1` and the outbound migration export are not affected. The returned XML itself is unchanged.
  Similarly, the action "Update all Business Cards in the Directory" and the bulk changes "Endpoints / Change Certificate" and "Endpoints / Change URL" can no longer be started multiple times in parallel from the management UI.
* If you run phoss SMP behind a reverse proxy using `smp.publicurl.mode = forwarded-header` or `smp.publicurl.mode = x-forwarded-header`, **the generated URLs may change**, because three port handling bugs were fixed: a non-default port in the `Forwarded` HTTP header was dropped, the port of the incoming request was never used as a fallback, and a port contained in `X-Forwarded-Host` was emitted twice next to `X-Forwarded-Port`. Bracketed IPv6 host literals like `[2001:db8::1]:8443` are now split correctly as well.
  After the upgrade, verify the URLs returned by a `GET /{ServiceGroupId}`. If you set `smp.publicurl` explicitly, nothing changes for you.
  See the [Configuration](Configuration#backend) page for the description of the modes.
* If the Content Security Policy is enabled (`csp.enabled`, the default), the management UI now additionally sends `frame-ancestors 'none'`, `base-uri 'self'`, `form-action 'self'` and `object-src 'none'`.
  This means the management UI **can no longer be embedded in an `<iframe>`** - e.g. inside a company portal. If you need that, the policy must be adopted.
  See the [Security](Security) page for details.
* The relaxed TLS hostname verification for the SML management service is now only applied, if the host of the SML management service URL is exactly `localhost` or `127.0.0.1`. Previously any URL merely *containing* the text "localhost" disabled the TLS hostname verification.
  Test setups that used a host name like `localhost.example.org` therefore now require a certificate that matches the host name.
* The `Bearer` scheme of the REST API `Authorization` HTTP header is now matched case-insensitively (`bearer`, `BEARER`, ...), as required by RFC 9110. The token value itself is used unchanged, so existing clients keep working.

## SQL backend

* The new database migration `V35` is applied automatically at startup. It adds the nullable column `job_type varchar(100)` and the index `IX_smp_long_running_job_jt` to the table `smp_long_running_job`, for MySQL, PostgreSQL, Oracle, DB2 and SQL Server.
  If you apply the migrations manually, or if the JDBC user has no DDL permissions, make sure that `V35` is applied before starting - without the column, storing a long running job result (as done by the new Service Group export) fails.
  Long running job results created before this version keep an empty job type and therefore never match a job type filter.

## XML backend

Nothing to do.

## MongoDB backend

* Four indexes are now created on the collection `smp-serviceinfo` at startup: `id`, `sgid`, `processes.endpoints.endpointreference` and `processes.endpoints.transportprofile`. On a large installation the **first** startup after the upgrade therefore takes noticeably longer, while the indexes are built. Subsequent startups are unaffected.
* The pages "Endpoints / Change URL" and "Endpoints / Change Certificate" now evaluate the endpoint usage inside MongoDB, using aggregations that are allowed to use disk. Note that MongoDB Atlas shared tier clusters (M0, M2 and M5) may not support that option.
* **The REST API `GET /servicegroupids/all` returns different data now**: it previously returned the owner IDs instead of the Service Group IDs. The same bug affected the Service Group import and the pages "Endpoints (Tree view)" and "Tasks/Problems". If you built on the previous - wrong - output, your client needs to be adapted.
* The deprecation state of a Transport Profile is now stored in the BSON field `state` instead of the obsolete field `deprecated`, so that a changed state is no longer silently lost. Existing data is still read correctly, so no action is required.

# Upgrade from 8.1 to 8.2

The management UI was migrated from Bootstrap 4 to Bootstrap 5 (5.3.8).
This affects the rendering of the UI only - the REST API, the data models and the storage backends are unchanged, so no data migration is needed.

* If you use the configuration property `webapp.imprint.cssclasses`, its value must be changed from Bootstrap 4 to Bootstrap 5 CSS class names.
  Example: `mx-3 badge badge-primary` (Bootstrap 4) becomes `mx-3 badge text-bg-primary` (Bootstrap 5).
  Class names that no longer exist in Bootstrap 5 are simply ignored by the browser, so the imprint stays visible but is rendered unstyled.
  See the [Bootstrap 5 migration guide](https://getbootstrap.com/docs/5.3/migration/) for the full list of renamed CSS classes.
* No other configuration property was changed by the Bootstrap 5 migration.
* Recommended (optional): set the new configuration property `smp.rest.auth.errordetails` to `false`, so that failed REST API authentications no longer reveal whether a specific user exists.
  For backwards compatibility it defaults to `true`.
  See the [Security](Security) page for details.

# Upgrade from 8.1.x to 8.1.4 or higher

* The configuration property `target-database` is now deprecated.
  The preferred key is `jdbc.database-type`.
  The old key is still supported as a fallback if the new key is not set, so no immediate action is required.
* The configuration property `jdbc.schema-create` is now deprecated.
  The preferred key is `smp.flyway.jdbc.schema-create`.
  The old key is still supported as a fallback if the new key is not set, so no immediate action is required.
* New optional Flyway configuration properties are available: `smp.flyway.history-table`, `smp.flyway.debug-mode`, and `smp.flyway.repair-mode`.
  See the [Configuration](Configuration#sql) page for details.

# Upgrade from 8.0 to 8.1

* Some SQL database migrations via Flyway are performed.
  Some tables are created *without* a primary key because they don't need one.

# Upgrade from 8.0.x to 8.0.16 or higher

* When using the SQL backend, it is possible that the selected SML from the "SMP settings" is lost.
  To resolve this, simply re-select the proper SML on the "SMP Settings" page and press "Save" again.
  This bug was resolved in v8.1.3 - so if you were on 8.0.15 or lower and did not try to install any version below 8.1.3 you will not face the issue. 

# Upgrade from 7.2 to 8.0

The minimum requirement to run phoss SMP is Java 17. It runs with Java 21 as well.

Also an update from JakartaEE 9 to JakartaEE 10 was performed which means, that at least
**Apache Tomcat v10.1.x** or **Jetty 12.x** are required to run phoss SMP.

* Removed support for the configuration property `smp.publicurl.mode` value `dynamic-participant`

# Upgrade from 7.1 to 7.2

Nothing to do.

# Upgrade from 7.0 to 7.1

Nothing to do.
The primary reason for the minor version bump is the update to support Peppol SMP specification 1.3.0 (SHA-256).

# Upgrade from 6.0 to 7.0

The minimum requirement to run phoss SMP is Java 11. It runs with Java 17 and Java 21 as well.

Also an update from JavaEE to JakartaEE 9 was performed which means, that at least
**Apache Tomcat v10.0.x** or **Jetty 11.x** are required to run phoss SMP.

# Upgrade from 5.7 to 6.0

## General

The configuration system has been updated, so that system properties and environment variables can be used to configure parts of the system.
The resolution of the new configuration file is described at https://github.com/phax/ph-commons/wiki/ph-config

Now the content of all the previous configuration files **should be merged** into the single file `application.properties`.
Just copy all the lines from `webapp.properties` and `smp-server.properties` and **append** it to the existing `application.properties`.
If you don't have `application.properties` but only `pd-client.properties` (which was obsoleted ages ago in v5.3 and is no longer supported in v6.x) then first rename `pd-client.properties` to `application.properties` and then append the contents of the other files.
The old files `webapp.properties` and `smp-server.properties` can be removed.
For the sake of backwards compatibility, the old files are still read - this feature will be removed in the next major release.

Note: the default encoding of the files changed from `ISO-8859-1` to `UTF-8`.

The following system properties are no longer supported and their existence will lead to a startup error:
* `peppol.smp.server.properties.path`
* `smp.server.properties.path`
* `peppol.smp.webapp.properties.path`
* `smp.webapp.properties.path`

The following environment variables are no longer supported and their existence will lead to a startup error:
* `SMP_SERVER_CONFIG`
* `SMP_WEBAPP_CONFIG`

Note: for backwards compatibility, the old files with the old names will still be read - this feature will be removed in the next major release.

The following configuration properties, that are the defaults for the settings, have been renamed:
* `sml.needed` &rarr; `sml.required`
* `sml.active` &rarr; `sml.enabled`
* `smp.peppol.directory.integration.required` &rarr; `smp.directory.integration.required`
* `smp.peppol.directory.integration.enabled` &rarr; `smp.directory.integration.enabled`
* `smp.peppol.directory.integration.autoupdate` &rarr; `smp.directory.integration.autoupdate`
* `smp.peppol.directory.hostname` &rarr; `smp.directory.hostname`

Support for Vagrant has been removed. Docker support is untouched.

## SQL backend

Flyway has been updated to the latest version v9.x which does not support MySQL 5.7 anymore.
Please see the [Flyway Release Notes](https://flywaydb.org/documentation/learnmore/releaseNotes) for all details.

## XML backend

Nothing to do

## MongoDB backend

Nothing to do

# Upgrade from 5.6 to 5.7

## General

* The name of the configuration properties for SMP client proxy configuration changed. See https://github.com/phax/peppol-commons#configuration for details.
    * `http.proxyHost` is now `http.proxy.host`
    * `http.proxyPort` is now `http.proxy.port`
    * `http.proxyUsername` is now `http.proxy.username`
    * `http.proxyPassword` is now `http.proxy.password`
    * `http.nonProxyHosts` is now `http.proxy.nonProxyHosts`
    * `http.useSystemProperties` is now deprecated
* The name of the configuration properties for Directory client configuration changed. See https://github.com/phax/phoss-directory#client-configuration-properties for details.
    * `keystore.type` is now `pdclient.keystore.type`
    * `keystore.path` is now `pdclient.keystore.path`
    * `keystore.password` is now `pdclient.keystore.password`
    * `keystore.key.alias` is now `pdclient.keystore.key.alias`
    * `keystore.key.password` is now `pdclient.keystore.key.password`
    * `truststore.type` is now `pdclient.truststore.type`
    * `truststore.path` is now `pdclient.truststore.path`
    * `truststore.password` is now `pdclient.truststore.password`
    * `http.proxyHost` is now `http.proxy.host`
    * `http.proxyPort` is now `http.proxy.port`
    * `proxy.username` is now `http.proxy.username`
    * `proxy.password` is now `http.proxy.password`
    * `connect.timeout.ms` is now `http.connect.timeout.ms`
    * `request.timeout.ms` is now `http.request.timeout.ms`
    * `https.proxyHost` is no longer supported
    * `https.proxyPort` is no longer supported

## SQL backend

All the necessary changes should be performed automatically using [Flyway](https://flywaydb.org/).
If you disabled Flyway make sure, your database is compliant to V19 (5.7.0) of the scheme.

This version ships with initial support for **DB2**. This DB system is still considered experimental, so **handle with care**.

See these folders for the DDL scripts:
* MySQL: https://github.com/phax/phoss-smp/tree/master/phoss-smp-backend-sql/src/main/resources/db/migrate-mysql
* PostgreSQL: https://github.com/phax/phoss-smp/tree/master/phoss-smp-backend-sql/src/main/resources/db/migrate-postgresql
* Oracle: https://github.com/phax/phoss-smp/tree/master/phoss-smp-backend-sql/src/main/resources/db/migrate-oracle
* DB2: https://github.com/phax/phoss-smp/tree/master/phoss-smp-backend-sql/src/main/resources/db/migrate-db2

# Upgrade from 5.5 to 5.6

## SQL backend

All the necessary changes should be performed automatically using [Flyway](https://flywaydb.org/).
If you disabled Flyway make sure, your database is compliant to V17 (5.6.0) of the scheme.

See these folders for the DDL scripts:
* MySQL: https://github.com/phax/phoss-smp/tree/master/phoss-smp-backend-sql/src/main/resources/db/migrate-mysql
* PostgreSQL: https://github.com/phax/phoss-smp/tree/master/phoss-smp-backend-sql/src/main/resources/db/migrate-postgresql
* Oracle: https://github.com/phax/phoss-smp/tree/master/phoss-smp-backend-sql/src/main/resources/db/migrate-oracle

## XML backend

Nothing to do

## MongoDB backend

Nothing to do

# Upgrade from 5.4 to 5.5

## SQL backend

All the necessary changes should be performed automatically using [Flyway](https://flywaydb.org/).
If you disabled Flyway make sure, your database is compliant to V14 (5.5.0 and 5.5.1) or V15 (5.5.2+) of the scheme.

See these folders for the DDL scripts:
* MySQL: https://github.com/phax/phoss-smp/tree/master/phoss-smp-backend-sql/src/main/resources/db/migrate-mysql
* PostgreSQL: https://github.com/phax/phoss-smp/tree/master/phoss-smp-backend-sql/src/main/resources/db/migrate-postgresql

## XML backend

Nothing to do

## MongoDB backend

Nothing to do

# Upgrade from 5.3 to 5.4

## SQL backend

All the necessary changes should be performed automatically using [Flyway](https://flywaydb.org/).
If you disabled Flyway make sure, your database is compliant to V3 of the scheme.

See these folders for the DDL scripts:
* MySQL: https://github.com/phax/phoss-smp/tree/master/phoss-smp-backend-sql/src/main/resources/db/migrate-mysql
* PostgreSQL: https://github.com/phax/phoss-smp/tree/master/phoss-smp-backend-sql/src/main/resources/db/migrate-postgresql

## XML backend

Nothing to do

## MongoDB backend

Nothing to do

# Upgrade from 5.2 to 5.3

## General

**Before upgrading to 5.3, please make sure that you have 5.2.x running. An update from previous versions may have unexpected side effects.**

* When using the environment variable `DIRECTORY_CLIENT_CONFIG` to locate the `pd-client.properties` file:
    * you need to instead use the environment variable `CONFIG_FILE` and the file should be renamed to `application.properties`
* When using the system property `peppol.pd.client.properties.path` or `pd.client.properties.path` to locate the `pd-client.properties` file
    * you need to instead use the system property `config.file` and the file should be renamed to `application.properties`
* Note: the goal of these preparations is to harmonize the configuration system of the SMP, so that future versions only use a single configuration file.

## SQL backend

* The SQL backend was changed from EclipseLink to native JDBC.
* Additionally FlyWay was introduced for SQL version management. This creates a new table `flyway_schema_history` and needs CREATE, DROP, INDEX and ALTER rights for the database user.
* Additionally PostgreSQL was added as a new supported database system
* The database table "smp_user" is removed, and all users are integrated into the "internal" user management. Due to internal requirements the usernames needed to be changed. The old name `abc` was automatically transformed to `abc@example.org`. The password was taken over unchanged - compared to the DB table it is now only stored as a hash value. This login name can be easily edited under "Administration | Security | User management". So if you are using the REST API to communicate with the SMP please make sure to use the updated user name for authentication.

## XML backend

Nothing to do

## MongoDB backend

Nothing to do

# Upgrade from 5.0 or 5.1 to 5.2

## General

The names of the WAR files changed: 
* `peppol-smp-server-webapp-sql` &rarr; `phoss-smp-webapp-sql`  
* `peppol-smp-server-webapp-xml` &rarr; `phoss-smp-webapp-xml`

## SQL backend

An update of the database structure is necessary. Please see the DDL instructions in https://github.com/phax/phoss-smp/blob/master/phoss-smp-backend-sql/database_backups/update-5.2.0-mysql.sql

```sql
ALTER TABLE `smp_service_metadata_redirection` ADD COLUMN `certificate` LONGTEXT NULL;
ALTER TABLE `smp_service_metadata_redirection` MODIFY `certificateUID` VARCHAR(256) NULL;
```

For DB2:

```sql
ALTER TABLE smp_service_metadata_redirection ADD COLUMN certificate CLOB NULL;
ALTER TABLE smp_service_metadata_redirection ALTER COLUMN certificateUID DROP NOT NULL;
```
Hint for DB2: it is suggested to REORG your tables afterwards (see http://publib.boulder.ibm.com/infocenter/db2e/v9r1/index.jsp?topic=%2Fcom.ibm.db2e.doc%2Fsqlreorgt.html)

Basically a new column is added, and another column is made nullable.

The file https://github.com/phax/phoss-smp/blob/master/phoss-smp-backend-sql/database_backups/smp_mysql_20200220_v5.2.x.sql is an "all-inclusive" file to be used for new users of phoss-smp 5.2.x for MySQL.

The file https://github.com/phax/phoss-smp/blob/master/phoss-smp-backend-sql/database_backups/smp_postgresql_20200820_5.2.x.sql is an "all-inclusive" file to be used for new users of phoss-smp 5.2.x for PostgreSQL.


## XML backend

Nothing to do

# Upgrade from v5.0 to v5.1

Nothing to do

# Upgrade from v5.0.x to v5.0.4 or newer

It must be ensured that the new truststore (`truststore/complete-truststore.jks`) containing OpenPeppol v2 and v3 certificates is used.

# Upgrade from v5.0.0 to v5.0.1

The name of the WAR file changed. `peppol-smp-server-webapp-X.Y.Z` was changed to either `peppol-smp-server-webapp-xml-X.Y.Z.war` or `peppol-smp-server-webapp-sql-X.Y.Z.war` (depending on the backend you want to use). This was because of some weird application server logic in combination with EcliseLink JAR.

# Upgrade from v4.x to v5.0

To upgrade from version 4.x of the SMP to version 5.x of the SMP, please consider the following aspects:

  * Version 5 of the SMP server requires Java 8 both for development as well as for runtime. That means that also at least Tomcat 7 is recommended for execution.
  * When using the `sql` backend, another table must be added to the database. For MySQL, use the following DDL:
  
 ```sql
DROP TABLE IF EXISTS `smp_bce`;
CREATE TABLE `smp_bce` (
  `id` varchar(45) NOT NULL COMMENT 'Internal ID',
  `pid` varchar(255) NOT NULL COMMENT 'Participant/Business ID',
  `name` text NOT NULL COMMENT 'Entity name',
  `country` varchar(3) NOT NULL COMMENT 'Country code',
  `geoinfo` text COMMENT 'Geographical information',
  `identifiers` text COMMENT 'Additional identifiers',
  `websites` text COMMENT 'Website URIs',
  `contacts` text COMMENT 'Contact information',
  `addon` longtext COMMENT 'Additional information',
  `regdate` date DEFAULT NULL COMMENT 'Registration date',
  PRIMARY KEY (`id`),
  KEY `FK_pid` (`pid`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1 COMMENT='SMP Business Card Entitiy';
```

* There are a couple of new [[Configuration]] items in version 5 which may require customization. For all configuration items sensible default values are used so there is usually no need to change anything. See [[Configuration]] for all the details.
    * **`smp.truststore.path`**: The classpath - relative to the project - where the Java trust store (of type JKS) with the public certificates of the SMLs to communicate with are contained. This property is optional. If no trust store path is provided, the SML client caller trusts all SML https certificates.
    * **`smp.truststore.password`**: The password used to access the truststore.
    * **`smp.identifiertype`**: determine the identifier types to be used.
    * **`smp.rest.type`**: this property determines the layout of the REST responses.
