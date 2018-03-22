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

[bonita-embedded-bpm](https://github.com/PierrickVouletBonitasoft/bonita-embeddedBPM/tree/master/bonita-embedded-bpm) module

* Contains all dependencies (see issues)
* Regroup extra development to ease the integration in any Custom Application

# Limitations

- REST API

The REST API layer of Bonita is linked to the Bonita Portal Web Application. In the case of EmbeddedBPM, we do not always have a Web Application Server hosting. An extra analysis is required to see if it is possible to have this layer embedded and what would be the limitations.

- Transaction Management

There are theorically no limitations for the TM you can use. It is recommended to use Bitronix as it is integrated in the Tomcat bundle though.

- DB

The limitations are the usual ones, nothing specific to EmbeddedBPM. By default we do use H2 because it does not require any DB installation.

- PlatformSetupTool and Custom Application in the same JVM (Spring context)

# Known issues

## Dependencies
* Conflict management
    + (short-term) Shading
    + (long-term) Lower number of dependencies
* Dependency tree

```
[INFO] org.bonitasoft.engine:bonita-embedded-bpm:jar:7.6.3
[INFO] +- org.bonitasoft.engine:bonita-client:jar:7.6.3:compile
[INFO] |  +- org.apache.httpcomponents:httpclient:jar:4.5.2:compile
[INFO] |  +- org.apache.httpcomponents:httpcore:jar:4.4.4:compile
[INFO] |  +- commons-logging:commons-logging:jar:1.2:compile
[INFO] |  +- com.thoughtworks.xstream:xstream:jar:1.4.10:compile
[INFO] |  +- xmlpull:xmlpull:jar:1.1.3.1:compile
[INFO] |  +- xpp3:xpp3_min:jar:1.1.4c:compile
[INFO] |  +- org.apache.httpcomponents:httpmime:jar:4.5.2:compile
[INFO] |  +- commons-codec:commons-codec:jar:1.7:compile
[INFO] |  \- org.bonitasoft.engine:bonita-common:jar:7.6.3:compile
[INFO] +- org.bonitasoft.engine:bonita-server:jar:7.6.3:compile
[INFO] |  +- commons-beanutils:commons-beanutils:jar:1.9.2:compile
[INFO] |  +- commons-collections:commons-collections:jar:3.2.2:compile
[INFO] |  +- com.fasterxml.jackson.core:jackson-databind:jar:2.9.0:compile
[INFO] |  +- com.fasterxml.jackson.core:jackson-annotations:jar:2.9.0:compile
[INFO] |  +- com.fasterxml.jackson.core:jackson-core:jar:2.9.0:compile
[INFO] |  +- org.bonitasoft.platform:platform-setup:jar:7.6.3:compile
[INFO] |  +- ch.qos.logback:logback-classic:jar:1.1.3:compile
[INFO] |  +- ch.qos.logback:logback-core:jar:1.1.3:compile
[INFO] |  +- org.springframework:spring-tx:jar:4.3.7.RELEASE:compile
[INFO] |  +- org.springframework:spring-jdbc:jar:4.3.7.RELEASE:compile
[INFO] |  +- commons-cli:commons-cli:jar:1.2:compile
[INFO] |  +- org.bonitasoft.platform:platform-resources:jar:7.6.3:compile
[INFO] |  +- commons-io:commons-io:jar:2.5:compile
[INFO] |  +- org.springframework:spring-context:jar:4.3.7.RELEASE:compile
[INFO] |  +- org.springframework:spring-aop:jar:4.3.7.RELEASE:compile
[INFO] |  +- org.springframework:spring-beans:jar:4.3.7.RELEASE:compile
[INFO] |  +- org.springframework:spring-expression:jar:4.3.7.RELEASE:compile
[INFO] |  +- org.codehaus.groovy:groovy-all:jar:2.4.4:compile
[INFO] |  +- commons-fileupload:commons-fileupload:jar:1.2.2:compile
[INFO] |  +- org.springframework:spring-core:jar:4.3.7.RELEASE:compile
[INFO] |  +- org.hibernate:hibernate-entitymanager:jar:4.3.11.Final:compile
[INFO] |  +- org.jboss.logging:jboss-logging:jar:3.1.3.GA:compile
[INFO] |  +- org.jboss.logging:jboss-logging-annotations:jar:1.2.0.Beta1:compile
[INFO] |  +- dom4j:dom4j:jar:1.6.1:compile
[INFO] |  +- xml-apis:xml-apis:jar:1.0.b2:compile
[INFO] |  +- org.hibernate.common:hibernate-commons-annotations:jar:4.0.5.Final:compile
[INFO] |  +- org.hibernate.javax.persistence:hibernate-jpa-2.1-api:jar:1.0.0.Final:compile
[INFO] |  +- org.apache.commons:commons-lang3:jar:3.3.2:compile
[INFO] |  +- com.sun.xml.bind:jaxb-xjc:jar:2.2.7:compile
[INFO] |  +- com.sun.xml.bind:jaxb-core:jar:2.2.7:compile
[INFO] |  +- com.sun.istack:istack-commons-runtime:jar:2.16:compile
[INFO] |  +- org.eclipse.jdt.core.compiler:ecj:jar:4.6.1:compile
[INFO] |  +- org.javassist:javassist:jar:3.18.1-GA:compile
[INFO] |  +- net.sf.ehcache:ehcache-core:jar:2.4.7:compile
[INFO] |  +- org.apache.xbean:xbean-classloader:jar:3.7:compile
[INFO] |  +- org.hibernate:hibernate-core:jar:4.3.11.Final:compile
[INFO] |  +- antlr:antlr:jar:2.7.7:compile
[INFO] |  +- org.jboss:jandex:jar:1.1.0.Final:compile
[INFO] |  +- org.mindrot:jbcrypt:jar:0.3m:compile
[INFO] |  +- org.slf4j:slf4j-api:jar:1.6.1:compile
[INFO] |  +- org.quartz-scheduler:quartz:jar:2.2.1:compile
[INFO] |  +- c3p0:c3p0:jar:0.9.1.1:compile
[INFO] |  \- org.apache.commons:commons-collections4:jar:4.0:compile
[INFO] +- junit:junit:jar:4.12:test
[INFO] |  \- org.hamcrest:hamcrest-core:jar:1.3:test
[INFO] +- com.h2database:h2:jar:1.3.170:test
[INFO] +- org.codehaus.btm:btm:jar:2.1.3:test
[INFO] |  \- javax.transaction:jta:jar:1.1:test
[INFO] \- com.jolbox:bonecp:jar:0.8.0.RELEASE:test
[INFO]    \- com.google.guava:guava:jar:15.0:test
```