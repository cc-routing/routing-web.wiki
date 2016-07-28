# Configuration
## Server port
* Command line parameter
    * `-Dserver.port=8084`

# REST
# Spring Boot Application
## Description
* Replaces all the XML descriptors
* Launches required scans and such

## Implementation & deployment
### Maven
#### Main class
```java
@SpringBootApplication
public class Application extends SpringBootServletInitializer {

    @Override
    protected SpringApplicationBuilder configure( SpringApplicationBuilder application ) {
        return application.sources( Application.class );
    }

    public static void main( String[] args ) {
        SpringApplication.run( Application.class, args );
    }
}
```

#### Pom
```xml
...
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>1.3.3.RELEASE</version>
</parent>
...
<dependencies>
    ...
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-tomcat</artifactId>
        <scope>provided</scope>
    </dependency>
   ...
</dependencies>
...
<build>
    ...
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <executions>
                <execution>
                    <goals>
                        <goal>repackage</goal>
                    </goals>
                    <configuration>
<mainClass>cz.certicon.routing.web.Application</mainClass>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
    ...
</build>
…
```

#### Run
* Deploy somehow

## Embedded runner
### Maven
#### Main class
* _See Main class part in implementation (above)_

#### Pom
* _See Maven part in implementation (above)_

#### Run
* `mvn spring-boot:run`

# Dependency injection
## Implementation
### Bean - the injected object
```java
@Component
@Scope(“singleton”) // see section “Scopes”
public class Xyz {
    private WrappedClass wrappedClass;
    public Xyz(){} // empty constructor
    Public WrappedClass getWrappedClass(){return wrappedClass;}
}
```

### Autowire - the injection
```java
...
@Autowire
private Xyz xyz;
...
```

## Scopes
### Singleton
* Application-wide scope

### Session
* Visibility inside a single session
* Does not work in Controller for some reason, solve

### Request
* Request-scoped, visible in a single request

### Prototype
* Unknown

# Template engines
## JSP
### Description
* Standard template engine for Java

### Issues
* Spring Boot limitations http://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-developing- web-applications.html#boot-features-jsp-limitations 

## FreeMarker
### Description
* Apache Template Engine http://freemarker.org/docs/ 

### Usage
* Create template at src/main/resources/templates/template.ftl
* Use just like any other .jsp
* Invoke arguments using ${arg_key}

### Example
* https://github.com/spring-projects/spring-boot/tree/master/spring-boot-samples/spring-boot-sample-web-freemarker 

## Thymeleaf
### Description
* http://www.thymeleaf.org/ 

### Issues
* Did not work

# Troubleshooting
## PostgreSQL NoSuchMethod after deploy
### Probable cause
* Incompatible libraries
* Postgres 8 driver, against a postgres 9 DB
* See http://stackoverflow.com/questions/29181574/caused-by-java-lang-nosuchmethoderror-org-postgresql-core-baseconnection-geten 

### Solution
*
```xml
<dependency>
  <groupId>org.postgis</groupId>
  <artifactId>postgis-jdbc</artifactId>
  <version>1.3.3</version>
  <scope>compile</scope>
  <exclusions>
    <exclusion>
      <groupId>org.postgis</groupId>
      <artifactId>postgis-stubs</artifactId>
    </exclusion>
  </exclusions>
</dependency>
```

## javax.servler.ServletContext.addServlet NoSuchMethodError
### Probable cause
* Incompatible libraries
* Some library adds incompatible javax.servlet dependency

### Solution
* See `Dependencies > servlet > Properties`,
* find which library has the dependency,
* Exclude or add manually 
```xml            
            <exclusions>
                <exclusion>
                    <groupId>javax.servlet</groupId>
                    <artifactId>servlet-api</artifactId>
                </exclusion>
            </exclusions>
```

## 404/Service not found
### Probable cause
* Wrong mapping
* Somehow each deployment maps differently (embedded ignores web root, deployment server does not)

### Solution
* Try different url (with/out root, …)

## Parameters do not show on page
### Probable cause
* Template engine does not work properly

### Solution
* Make sure the template engine is supported
* See http://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-developing-
web-applications.html#boot-features-jsp-limitations 

## Suggested fix does not work
### Probable cause
* Old files still present

### Solution
* Multiple clean&builds (2-3)

## Pass parameters to JavaScript
### Solution
* 
```html
th:attr="onclick='javascript:foo(\'' + ${bar} + '\');'"
<script th:inline=”javascript”>...var tmp = [[${param_name}]];...</script>
```
