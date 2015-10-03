#General requirements
According to the PEPPOL specification an SMP **MUST** run in the root of a domain (like `http://smp.example.org`) and must use port 80. Additionally the use of https is not allowed.

#Setting up Apache Tomcat
Tomcat must be set up with the following java system property:
`org.apache.tomcat.util.buf.UDecoder.ALLOW_ENCODED_SLASH = true`

This can be done by adding:
`-Dorg.apache.tomcat.util.buf.UDecoder.ALLOW_ENCODED_SLASH="true"`
as a JVM argument (Tomcat Properties -> Java -> Java Options) or
put it into the `catalina.sh` in Linux: 
```
JAVA_OPTS="$JAVA_OPTS -Dorg.apache.tomcat.util.buf.UDecoder.ALLOW_ENCODED_SLASH=true"
```

#Running the SMP
After starting up the SMP and navigating to the respective address in your browser (e.g. `localhost:8080/smp`) you will see an overview of all service groups managed on this server.

# Default login
To login to the management area use the username `admin@helger.com` and the password `password` for the initial login. Afterwards modify this in the user management!
