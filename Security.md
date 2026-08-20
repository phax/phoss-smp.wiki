## Security considerations

### Mandatory TLS on port 443

Since version 1.4.0 of the Peppol SMP specification (chapter 5.1 "The use of HTTPS"), TLS is mandatory:

> A service implementing the REST profile MUST use TLS (Transport Layer Security) and MUST be operated on port 443.

That means for a Peppol production SMP:
* HTTPS (TLS) is **required** for all access - plain HTTP is no longer allowed.
* The service **MUST** be operated on **port 443** only. Running on any other port (including the previously used port 80) is not conformant.

TLS is typically terminated on a reverse proxy in front of this SMP implementation (see below), so it is the reverse proxy that must listen on port 443 and forward the requests to the SMP.

### Reverse Proxy Configuration

As the SMP is publicly available and does not require a client certificate 
or anything the like it especially the modifying actions (HTTP `PUT`, `POST` and `DELETE`)
must be handled with special care to avoid man in the middle attacks.
Even though HTTP BasicAuth is used this is not really added security, as the username and password 
are only Base64 encoded - which is easily decodable - and are therefore vulnerable to 
Man in the Middle attacks.

Since v6.0.7 also a Bearer token can be used to identify a user. That is deemed to be more secure, as this token can only be used for the API.

Because TLS on port 443 is mandatory (see above), all actions - and especially the modifying ones - 
must be served via HTTPS. BasicAuth or Bearer Token is required anyway but the data is additionally not 
readable by third-parties because of the underlying transport security.

Currently the following predefined paths are available outside the minimum REST API:
* /ajax
* /error
* /favicon.ico
* /logout
* /ping (since 7.2.4)
* /public
* /resbundle
* /robots.txt
* /secure
* /smp-cspreporting
* /smp-status
* /stream

### Application Configuration

Additionally the following [[Configuration]] properties are deemed to be security relevant:

Frontend related:
* `global.debug` - set to `false` for less logging
* `global.debugjaxws` - set to `false` for less logging
* `webapp.startpage.participants.none` - set this to `true` to disable the listing of all maintained participant identifiers
* `webapp.public.login.enabled` (until v7.2.6) - set this to `false` to disable the display of the "Login" button in the public part
* `webapp.security.login.errordetails` (since v6.0.0) - set this to `false` to disable the display of what exactly went wrong on login (no such user, wrong password, etc.)
* `webapp.page.admin.monitoring.sessions.disabled` (since v6.0.0) - set this to `true`
* `webapp.systemmsg.usemarkdown` (since v6.0.1) - set this to `false` to disable the usage of Markdown (MD) in system messages
* `http.method.options.disabled` - set this to `false` to disable the support for the HTTP OPTIONS verb
* `csp.enabled` - set this to `true` to enable the Content Security Policy
* `csp.enabled.reporting` - set this to `false` to avoid that the server gets eventually swamped with CSP reports

Backend related:
* `smp.keystore.*` - defines the SMP secret key store
* `smp.truststore.*` - defines the SMP public trust store
* `smp.rest.log.exceptions` - set to `false` for less logging
* `smp.rest.payload.on.error` - set to `false` to not send payload back on error
* `smp.rest.auth.errordetails` (since v8.1.9) - set this to `false` to always return the same generic error message on a failed REST API authentication, so that it cannot be determined, whether a specific user exists or not
* `smp.rest.remote.queryapi.disabled` - set to `true` to avoid that your SMP can be used to DDOS other SMPs
* `smp.status.enabled` - set to `false` to not allow access to SMP server status information
* `smpclient.truststore.*` - defines the SMP client public trust store

Directory related:
* `pdclient.keystore.*` - defines the Directory client secret key store
* `pdclient.truststore.*` - defines the Directory client public trust store
