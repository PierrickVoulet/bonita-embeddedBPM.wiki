# Challenges

- Dependency to web application specific server resources
    * Use the "deploy" bundle
    * No dependencies
- Transaction Manager integration
    * Implementation done with Bitronix
    * Same limitation as any Bonita
    * Need to provide Spring context specific beans
- Database integration
    * Implementation done with H2
    * Same limitation as any Bonita
    * Need to add the right JDBC
- Platform initialization (DB creation and data initialization)
    * Leverage the Platform Setup Tool to create the DB
    * Resources are provided in any bundle
- License for Subscription editions
    * This requires to generate the key before the firt start
    * This can be done as usual with the resources provided in any bundle
    * This repository is based on Community edition

# Developed resources

[bonita-embedded-bpm](https://github.com/PierrickVouletBonitasoft/bonita-embeddedBPM/tree/master/bonita-embedded-bpm) library

* Depends on Bonita Engine & Client libraries provided by Bonita
* Regroup extra development to ease the integration in any custom application

# Limitations

- REST API

The REST API layer of Bonita comes with the Bonita Portal Web Application. When we integrate Bonita as Bonita Embedded BPM, there should not be any need of REST API access. If it is the case you may be trying to achieve another type of integration where the Bonita Engine and Bonita Portal Web Application are hosted separately as described in the official documentation [here](https://documentation.bonitasoft.com/bonita/7.6/two-main-types-of-deployment?searchRequest=integration#toc1) under the chapter 'Bonita Engine on a remote application server'.

- Transaction Management

There are theorically no limitations for the TM you can use. It is recommended to use Bitronix as it is integrated in the Tomcat bundle though.

- DB

The limitations are the usual ones, nothing specific to EmbeddedBPM. By default we do use H2 because it does not require any DB installation.

- PlatformSetupTool and Custom Application in the same JVM (Spring context)

# Known issues

## Dependencies

### Mandatory dependencies

These dependencies come from the Bonita Engine and Client libraries and cannot be removed. As any Java integration of a library into an application, it may come with conflict(s) as multiple versions of the same libraries could be required to execute a single application. Any professional library is backward compatible so the main type of conflict that may occur is if the application integrating the Bonita Embedded Engine uses an older version of libraries than Bonita uses on its side.

**Remove dependencies**

Bonita continuously consolidates the dependencies and may reduce its blueprint replacing with custom implementation or lightweight ones in future.

**Shading**

In the case of a conflict, one solution can be to shade related namespace(s) allowing cohabitation of multiple versions from the Bonita Embedded BPM library build provided in this project and/or from the application where it is integrated. Shading is a case by case solution, you can leverage Maven plugin for example in a application build to do so as documented [here](https://maven.apache.org/plugins/maven-shade-plugin/) is the Maven plugin you can use to do so in your application.

**Isolate any Bonita related execution**

This is not implemented yet but the idea is to provide a mode of execution that would launch any code depending on the Bonita Embedded BPM library from an isolated space avoiding any conflict with the application where it is integrated. The main options include the use of bundles, custom class loaders or multiple JVM processes.

The use of custom class loaders or multiple JVM processes seems error-prone and limited. The best candidate for such integration would be the use of bundles using OSGi or JPMS (Java 9). It is good to note that OSGi is the most mature and integrates pretty well with Spring.

```
org.bonitasoft.engine:bonita-embedded-bpm:jar:7.6.3
+- org.bonitasoft.engine:bonita-client:jar:7.6.3:compile
|  +- org.apache.httpcomponents:httpclient:jar:4.5.2:compile
|  +- org.apache.httpcomponents:httpcore:jar:4.4.4:compile
|  +- commons-logging:commons-logging:jar:1.2:compile
|  +- com.thoughtworks.xstream:xstream:jar:1.4.10:compile
|  +- xmlpull:xmlpull:jar:1.1.3.1:compile
|  +- xpp3:xpp3_min:jar:1.1.4c:compile
|  +- org.apache.httpcomponents:httpmime:jar:4.5.2:compile
|  +- commons-codec:commons-codec:jar:1.7:compile
|  \- org.bonitasoft.engine:bonita-common:jar:7.6.3:compile
+- org.bonitasoft.engine:bonita-server:jar:7.6.3:compile
|  +- commons-beanutils:commons-beanutils:jar:1.9.2:compile
|  +- commons-collections:commons-collections:jar:3.2.2:compile
|  +- com.fasterxml.jackson.core:jackson-databind:jar:2.9.0:compile
|  +- com.fasterxml.jackson.core:jackson-annotations:jar:2.9.0:compile
|  +- com.fasterxml.jackson.core:jackson-core:jar:2.9.0:compile
|  +- org.bonitasoft.platform:platform-setup:jar:7.6.3:compile
|  +- ch.qos.logback:logback-classic:jar:1.1.3:compile
|  +- ch.qos.logback:logback-core:jar:1.1.3:compile
|  +- org.springframework:spring-tx:jar:4.3.7.RELEASE:compile
|  +- org.springframework:spring-jdbc:jar:4.3.7.RELEASE:compile
|  +- commons-cli:commons-cli:jar:1.2:compile
|  +- org.bonitasoft.platform:platform-resources:jar:7.6.3:compile
|  +- commons-io:commons-io:jar:2.5:compile
|  +- org.springframework:spring-context:jar:4.3.7.RELEASE:compile
|  +- org.springframework:spring-aop:jar:4.3.7.RELEASE:compile
|  +- org.springframework:spring-beans:jar:4.3.7.RELEASE:compile
|  +- org.springframework:spring-expression:jar:4.3.7.RELEASE:compile
|  +- org.codehaus.groovy:groovy-all:jar:2.4.4:compile
|  +- commons-fileupload:commons-fileupload:jar:1.2.2:compile
|  +- org.springframework:spring-core:jar:4.3.7.RELEASE:compile
|  +- org.hibernate:hibernate-entitymanager:jar:4.3.11.Final:compile
|  +- org.jboss.logging:jboss-logging:jar:3.1.3.GA:compile
|  +- org.jboss.logging:jboss-logging-annotations:jar:1.2.0.Beta1:compile
|  +- dom4j:dom4j:jar:1.6.1:compile
|  +- xml-apis:xml-apis:jar:1.0.b2:compile
|  +- org.hibernate.common:hibernate-commons-annotations:jar:4.0.5.Final:compile
|  +- org.hibernate.javax.persistence:hibernate-jpa-2.1-api:jar:1.0.0.Final:compile
|  +- org.apache.commons:commons-lang3:jar:3.3.2:compile
|  +- com.sun.xml.bind:jaxb-xjc:jar:2.2.7:compile
|  +- com.sun.xml.bind:jaxb-core:jar:2.2.7:compile
|  +- com.sun.istack:istack-commons-runtime:jar:2.16:compile
|  +- org.eclipse.jdt.core.compiler:ecj:jar:4.6.1:compile
|  +- org.javassist:javassist:jar:3.18.1-GA:compile
|  +- net.sf.ehcache:ehcache-core:jar:2.4.7:compile
|  +- org.apache.xbean:xbean-classloader:jar:3.7:compile
|  +- org.hibernate:hibernate-core:jar:4.3.11.Final:compile
|  +- antlr:antlr:jar:2.7.7:compile
|  +- org.jboss:jandex:jar:1.1.0.Final:compile
|  +- org.mindrot:jbcrypt:jar:0.3m:compile
|  +- org.slf4j:slf4j-api:jar:1.6.1:compile
|  +- org.quartz-scheduler:quartz:jar:2.2.1:compile
|  +- c3p0:c3p0:jar:0.9.1.1:compile
   \- org.apache.commons:commons-collections4:jar:4.0:compile
```

### Flexible dependencies

These dependencies (DB driver(s), Data Source(s) and Transaction Manager) are mandatory to run the Bonita Engine. But they are flexible because they can chosen depending on the integration that want to be achieved. This following list is just an example based on the choices we made for the sample applications provided in this project.

```
+- com.h2database:h2:jar:1.3.170:test
+- org.codehaus.btm:btm:jar:2.1.3:test
|  \- javax.transaction:jta:jar:1.1:test
\- com.jolbox:bonecp:jar:0.8.0.RELEASE:test
   \- com.google.guava:guava:jar:15.0:test
```
