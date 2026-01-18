# Configuring Apache Tomcat

## Allow Encoded Slash

### Tomcat from v10 onwards

Make sure you set the attribute `encodedSolidusHandling` to `true` in your `server.xml`

```xml
<Connector
    ...
    encodedSolidusHandling="decode" />
```

### Tomcat before v10

Apache Tomcat must be set up with the following java system property:
`org.apache.tomcat.util.buf.UDecoder.ALLOW_ENCODED_SLASH = true`

It's also important that if you deploy as a WAR file, that "unpack WARs" is enabled (which it is by default).

This can be done by adding:
`-Dorg.apache.tomcat.util.buf.UDecoder.ALLOW_ENCODED_SLASH="true"`
as a JVM argument (Tomcat Properties -> Java -> Java Options) or
put it into the `catalina.sh` in Linux: 
```shell
CATALINA_OPTS="$CATALINA_OPTS -Dorg.apache.tomcat.util.buf.UDecoder.ALLOW_ENCODED_SLASH=true"
```

or `catalina.bat` on Windows:
```shell
set CATALINA_OPTS=%CATALINA_OPTS% -Dorg.apache.tomcat.util.buf.UDecoder.ALLOW_ENCODED_SLASH=true
```

## Session Storage

Since v8.0.12 the SQL version of phoss SMP by default creates a table `tomcat_sessions` which can be used to store session information there.
See [#424](https://github.com/phax/phoss-smp/issues/424) for the original ticket.

The example configuration for Tomcat and MySQL may look like this:

```xml
<Manager className="org.apache.catalina.session.PersistentManager" 
         saveOnRestart="true">
  <Store className="org.apache.catalina.session.JDBCStore" 
         connectionURL="jdbc:mysql://<MYSQL_HOST>:<PORT>/<DATABASE>"
         driverName="com.mysql.cj.jdbc.Driver"
         connectionName="<DB_USER>"
         connectionPassword="<DB_PASSWORD>"
         sessionTable="tomcat_sessions"
         sessionIdCol="session_id"
         sessionValidCol="valid_session"
         sessionMaxInactiveCol="max_inactive"
         sessionLastAccessedCol="last_access"
         sessionDataCol="session_data"/>
</Manager>
```

Please note that the column names for the table must be provided as stated in the above example!
