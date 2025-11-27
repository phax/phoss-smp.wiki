# Running behind an httpd

It is possible to run the SMP on an Tomcat (or the like) that is proxied via an httpd (e.g. per `mod_jk` or `mod_proxy`) to the public.
In this case and the SMP runs on Tomcat in a context different than ROOT, it is important to 
  * set the `smp.forceroot` configuration property to `true` (see [[Configuration]] for details) and 
  * to change the path of the SMP session cookie (usually JSESSIONID) from the original path to the destination path as well
  
Assuming you want to proxy the SMP from a local Tomcat (with active AJP connector on port 8009) running in context path `/smp` to the domain `test-smp.example.org` you might consider adding something (similar to) the following to your httpd `VirtualHost` configuration:
```
   ServerName  test-smp.example.org:80
   
   AllowEncodedSlashes NoDecode

   # Remove an optional 'Secure' flag from the cookie named JSESSIONID
   Header edit "Set-Cookie: JSESSIONID=" Secure " "

   ProxyPass         /  ajp://127.0.0.1:8009/smp/ nocanon
   ProxyPassReverse  /  ajp://127.0.0.1:8009/smp/
   ProxyPassReverse  /  http://test-smp.example.org/smp/
   
   # Change the path of the cookies as well (from "/smp" to "/")
   ProxyPassReverseCookiePath /smp /
```

**Note**: You can also proxy to http instead of ajp. In that case replace `ajp://127.0.0.1:8009/smp/` with `http://127.0.0.1:8080/smp/` (assuming Tomcat running on port 8080)
