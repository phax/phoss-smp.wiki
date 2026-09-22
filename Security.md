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
* `webapp.public.login.enabled` (until v7.2.6) - set this to `false` to disable the display of the "Login" button in the public part
* `webapp.security.login.errordetails` (since v6.0.0) - set this to `false` to disable the display of what exactly went wrong on login (no such user, wrong password, etc.). Since v8.4.4 this is the default, so that an unauthenticated user can no longer determine, whether a specific user exists or not
* `webapp.page.admin.monitoring.sessions.disabled` (since v6.0.0) - set this to `true`
* `webapp.systemmsg.usemarkdown` (since v6.0.1) - set this to `false` to disable the usage of Markdown (MD) in system messages
* `webapp.session.cookie.secure` (since v8.4.4) - set this to `true` to enforce the `Secure` flag of the session cookie. By default (`auto`) the flag is set, if `smp.publicurl` is an `https` URL
* `webapp.session.cookie.samesite` (since v8.4.4) - the value of the `SameSite` attribute of the session cookie. By default `Strict` is used, so that a browser does not send the session cookie on cross-site requests
* `http.method.options.disabled` - set this to `false` to disable the support for the HTTP OPTIONS verb
* `csp.enabled` - set this to `true` to enable the Content Security Policy
* `csp.enabled.reporting` - set this to `false` to avoid that the server gets eventually swamped with CSP reports

Backend related:
* `smp.keystore.*` - defines the SMP secret key store
* `smp.truststore.*` - defines the SMP public trust store
* `smp.rest.log.exceptions` - set to `false` for less logging
* `smp.rest.payload.on.error` - set to `false` to not send payload back on error
* `smp.rest.auth.errordetails` (since v8.2.0) - set this to `false` to always return the same generic error message on a failed REST API authentication, so that it cannot be determined, whether a specific user exists or not
* `smp.rest.remote.queryapi.disabled` - set to `true` to avoid that your SMP can be used to DDOS other SMPs
* `smp.status.enabled` - set to `false` to not allow access to SMP server status information
* `smp.totp.enabled` (since v8.4.3) - set this to `true` to enable the two-factor authentication of the management GUI. Disabled by default, see below
* `smpclient.truststore.*` - defines the SMP client public trust store

Directory related:
* `pdclient.keystore.*` - defines the Directory client secret key store
* `pdclient.truststore.*` - defines the Directory client public trust store

### Generic login error messages

Since v8.4.4 a failed login in the management GUI shows the same generic error message, no matter why
it failed. Up to and including v8.4.3 the details of the failure were shown by default, so that an
unauthenticated user could tell an unknown login name apart from a wrong password, and could
additionally learn that an account is deleted, disabled or lacks the required role - all of which is
user enumeration.

The behaviour is controlled by the [[Configuration]] property `webapp.security.login.errordetails`
(since v6.0.0), which now defaults to `false`. Set it to `true` for a development or a troubleshooting
installation, if the details are needed.

The detailed reason is not lost: every failed login is written to the audit log with the action `login`
and the reason (`no-such-loginname`, `invalid-password`, `user-is-deleted`, `user-is-disabled`,
`user-is-missing-required-roles`, ...), which is visible under *Administration / Audit* for logged in
administrators only.

The counterpart for the REST API is `smp.rest.auth.errordetails` (since v8.2.0), which still defaults
to `true` for backwards compatibility. Set it to `false` as well, so that a failed REST API
authentication does not reveal whether a specific user exists.

### Two-factor authentication (TOTP)

Since v8.4.3 the management GUI (`/secure`) can require a second authentication factor, based on
time-based one-time passwords (TOTP, [RFC 6238](https://datatracker.ietf.org/doc/html/rfc6238)) as
used by authenticator apps like Google Authenticator, Microsoft Authenticator or FreeOTP.
The REST API is not affected - it keeps using BasicAuth respectively Bearer tokens.

This is an **opt-in** feature. It is disabled by default and must be enabled explicitly with the
[[Configuration]] property `smp.totp.enabled = true`. Changing the property requires a restart.
While it is disabled, the two pages below are not created at all - so they are also not reachable by
URL - and existing enrollments are not enforced on login. The enrollments are retained though, so
disabling the property is a safe way out if something goes wrong, and re-enabling it makes all
previous enrollments effective again.

The name the SMP shows up with in the authenticator app is the application title by default, so every phoss SMP
installation looks the same. Set the [[Configuration]] property `smp.totp.issuer` to something instance specific
like `SMP smp.example.org` to tell them apart. Note that authenticator apps derive the displayed logo from their own
catalogue of well known services, so a self-hosted SMP will not get one - the `otpauth://` URI format defines no
parameter for a logo.

Once enabled, every user can enroll individually under *Administration / Two-factor authentication*:

* A new shared secret is created and displayed both as a QR code and as text for manual entry.
* The enrollment only becomes active after the user confirmed it with a code from the authenticator
  app, so a mistyped secret cannot lock the user out.
* On confirmation a set of 10 single-use recovery codes is shown **once**. Only their SHA-512 hashes
  are stored, so they cannot be recovered later - they must be written down at that moment. A
  recovery code can be entered instead of an authenticator code, and is consumed on use.
* An enrollment can be disabled again by the user at any time.

Users of the *Administrators* user group additionally get *Administration / Two-factor authentication
of all users*, which lists all users that started or finished an enrollment and allows resetting the
second factor of a single user - the way to help a user that lost both the authenticator device and
the recovery codes.

The parameters are the widely interoperable defaults: SHA-1, 6 digits and a 30 second time period,
accepting the previous and the next time slot to compensate clock drift. A one-time password can only
be used once - the time slot it was generated for is remembered per user and codes from that slot or
an older one are rejected, which is checked and stored atomically so that two parallel logins cannot
use the same code. Failed attempts are slowed down with an exponential backoff.

#### The second factor protects the management GUI only

The second factor guards the `/secure` management GUI. It does **not** guard the REST API, because
there is no way to prompt for a one-time password on an API call. A user who enabled TOTP therefore
still has an account whose login name and password grant full write access - creating, changing and
deleting Service Groups, endpoints and Business Cards - through HTTP Basic Auth.

Enabling TOTP alone does not secure an account against a stolen password. To close that gap, use
per-user Bearer tokens for all API access, and treat the password of an API-capable user as a
credential of the same value as before.

#### Storage of the secrets

The shared secrets are stored in the configured backend - the table `smp_sectotp` for SQL, the
collection `smp-user-totp` for MongoDB and the file `smp-user-totp.xml` for the XML backend.

They are stored **unencrypted**. The recovery codes are stored as unsalted SHA-512 hashes and cannot
be recovered, but the TOTP shared secret is the second factor itself - anyone who can read the
backend can generate valid one-time passwords for every enrolled user indefinitely, without leaving a
trace in the SMP.

Protect the backend accordingly: restrict the database account and the network path to it, keep the
`webapp.datapath` directory readable only by the servlet container user for the XML backend, and
treat database dumps and backups as containing authentication secrets. If a backend is suspected to
be compromised, reset the enrollment of every user via *Administration / Two-factor authentication of
all users* - a reset invalidates the old secret and the old recovery codes.

#### Throttling of the second factor

Failed second factor validations are slowed down with an exponential backoff, capped at 30 seconds.

The counter is kept **per user**, using the `LoginThrottlePerIP` of ph-oton under a dedicated key -
the user ID with the suffix `-totp`. Only a successful second factor of that user clears it.

Three resets that would otherwise be available to an attacker are closed that way. A counter kept in
the session would be reset by discarding the session cookie. A counter kept per IP address would be
reset by rotating the source address. And the throttle key of the first factor is cleared on every
successful login, which an attacker that brute forces the second factor can trigger at will, because
they know the password by definition - hence the separate key.

Throttling per user is safe here, unlike for the first factor: the second factor is only ever reached
after the password was accepted, so nobody can drive up the counter of a user whose password they do
not already have.
