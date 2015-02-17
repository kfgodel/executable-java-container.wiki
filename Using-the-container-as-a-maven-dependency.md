Before we start you need to have some knowledge of [maven and what a pom file is for](http://maven.apache.org/guides/introduction/introduction-to-the-pom.html).  
I will assume you are somehow familiar with maven (without being an expert), and of course, Java.

# Your code
Start by creating a maven project with at least one class.  
This class will be our entry point to the application, so we will need a main method:   

```java
package ar.com.kfgodel.executablejava;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.tanukisoftware.wrapper.WrapperManager;
import java.io.IOException;

public class ExecutableMain {
    public static Logger LOG = LoggerFactory.getLogger(ExecutableMain.class);

    public static void main(String[] args) throws IOException {
        LOG.info("Example app - Replace this application jar with your own in app/executable-app.jar");

        // Hook that will tell us when the VM is shutting down, so we can free resources or whatever
        Runtime.getRuntime().addShutdownHook(new Thread() {
            @Override
            public void run() {
                LOG.debug("Stopped example app");
            }
        });
        
        LOG.info("Started example app");
        LOG.info("Press 'r' to restart the hosting JVM. Anything else to end the app");
        
        int readCHar = System.in.read();
        if((char)readCHar == 'r'){
            LOG.info("Restart requested");
            WrapperManager.restart();
        }else{
            LOG.info("Stop requested");
            WrapperManager.stop(0);
        }
    }
}
```

# Dependencies

WrapperManager is the class that allows you to communicate with the container and can manage the JVM your code runs into (stop, restart, and a other cool stuff [check Tanuki's page for details](http://wrapper.tanukisoftware.com/doc/english/example.html#TestWrapper-internal) ).  
It's an optional class (you don't need it if not messing with the VM), but if you do, you will need to include its jar as a dependency:  

```xml
    <!-- Communication classes to manage executable host container -->
    <dependency>
        <groupId>org.tanukisoftware</groupId>
        <artifactId>wrapper</artifactId>
        <version>3.5.25</version>
        <scope>provided</scope>
    </dependency>
```

That's probably not in the public maven repository, so you will need to include another custom repo to fetch the jar:
```xml
  <repositories>
    <repository>
      <id>kfgodel_mosquito</id>
      <name>Repo Mosquito</name>
      <url>http://kfgodel.info:8081/nexus/content/groups/public/</url>
    </repository>
  </repositories>
```

In the example I'm also using slf4j for logging output:
```xml
    <!-- Logging -->
    <dependency>
      <groupId>org.slf4j</groupId>
      <artifactId>slf4j-api</artifactId>
      <version>${version.slf4j}</version>
    </dependency>
    <dependency>
      <groupId>ch.qos.logback</groupId>
      <artifactId>logback-core</artifactId>
      <version>${version.logback}</version>
    </dependency>
    <dependency>
      <groupId>ch.qos.logback</groupId>
      <artifactId>logback-classic</artifactId>
      <version>${version.logback}</version>
    </dependency>
```

# Customizing the build process
In order to generate a self contained zip package with the application, we will need to tweak the build process a little.  
In particular there are two *non standard* things we need to do:  

* Generate a single jar for all your code **and** all your dependencies (this will be our executable application)
* Package the executable container with your application in a zip file as the build process output  

(So we actually have two outputs, the jar and the zip file)