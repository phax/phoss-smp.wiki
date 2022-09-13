## Security considerations

### Reverse Proxy Configuration

As the SMP is publicly available on HTTP port 80 and does not require a client certificate 
or anything the like it especially the modifying actions (HTTP `PUT`, `POST` and `DELETE`)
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

Currently the following predefined paths are available outside the minimum REST API:
* /ajax
* /error
* /favicon.ico
* /logout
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
* `webapp.public.login.enabled` - set this to `false` to disable the display of the "Login" button in the public part
* `webapp.security.login.errordetails` (since 6.0.0) - set this to `false` to disable the display of what exactly went wrong on login (no such user, wrong password, etc.)
* `webapp.page.admin.monitoring.sessions.disabled` (since 6.0.0) - set this to `true`
* `webapp.systemmsg.usemarkdown` (since 6.0.1) - set this to `false` to disable the usage of Markdown (MD) in system messages
* `http.method.options.disabled` - set this to `false` to disable the support for the HTTP OPTIONS verb
* `csp.enabled` - set this to `true` to enable the Content Security Policy
* `csp.enabled.reporting` - set this to `false` to avoid that the server gets eventually swamped with CSP reports

Backend related:
* `smp.keystore.*` - defines the SMP secret key store
* `smp.truststore.*` - defines the SMP public trust store
* `smp.rest.log.exceptions` - set to `false` for less logging
* `smp.rest.payload.on.error` - set to `false` to not send payload back on error
* `smp.rest.remote.queryapi.disabled` - set to `true` to avoid that your SMP can be used to DDOS other SMPs
* `smp.status.enabled` - set to `false` to not allow access to SMP server status information
* `smpclient.truststore.*` - defines the SMP client public trust store

Directory related:
* `pdclient.keystore.*` - defines the Directory client secret key store
* `pdclient.truststore.*` - defines the Directory client public trust store
