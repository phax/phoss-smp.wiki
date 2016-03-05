#Building for WildFly 9.x
Starting from version 4.1.1 the configuration should be suitable "as-is" for Wildfly (but I didn't test it).

JBoss WildFly is a relatively new application server and requires some special compile time configuration because of it's OSGI basis. So you need to compile your own version for WildFly!

All you need to do is to compile the whole project using the [Apache Maven profile](http://maven.apache.org/guides/introduction/introduction-to-profiles.html) `wildfly` like this:
```
mvn clean install -P wildfly
```
