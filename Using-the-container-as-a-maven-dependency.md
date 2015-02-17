Before we start you need to have some knowledge of [maven and what a pom file is for](http://maven.apache.org/guides/introduction/introduction-to-the-pom.html).  
I will assume you are somehow familiar with maven (without being an expert), and of course, Java.

This page explains how to bundle the container as part of your application. If you are looking for ways to use the container as a standalone [check here](https://github.com/kfgodel/executable-java-container/wiki/Using-executable-java-container-as-a-standalone-container).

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

* Generate a single jar for all your code **and** all your dependencies (this will be our executable application). Also known as uber-jar.
* Package the native container with your application in a zip file as the final ouput of the build process  
(So the build process will generate two artifacts, the jar and the zip file)

### Generating a single jar with everything
The native executable container expects one single jar named "executable-app.jar" inside the app folder, so we need to make sure everything that's needed to run our code is contained in that jar, and that it's executable.  

To make an executable jar, the jar manifest must include a reference to the class that's the entry point of your code:  
```xml
        <!-- 1º Executable jar -->
      <plugin>
        <artifactId>maven-jar-plugin</artifactId>
        <version>${version.plugin.jar}</version>
        <configuration>
          <!-- Needed to match container expected jar file -->
          <finalName>executable-app</finalName>
          <archive>
            <manifest>
              <addClasspath>true</addClasspath>
              <mainClass>ar.com.kfgodel.executablejava.ExecutableMain</mainClass>
            </manifest>
              <manifestEntries>
                <Build-JVM>${java.vm.name} - ${java.vm.vendor}</Build-JVM>
                <Build-OS>${os.name} - Version: ${os.version}</Build-OS>
                <Application-GroupId>${project.groupId}</Application-GroupId>
                <Application-Artifact>${project.artifactId}</Application-Artifact>
                <Application-Version>${project.version}</Application-Version>
              </manifestEntries>
          </archive>
        </configuration>
      </plugin>
```
I use to include extra metadata about the app itself (though it's not really needed) as manifest entries.  
That will make us an executable jar, however if you test it in the console, you will probably get a class def found error.
> java -jar executable-app.jar

The jar is executable, but it doesn't contain any dependency class. In order to bundle the dependency code into our jar, we need to use maven shade plugin. This plugin not only packages everything in one single jar file, but it also allows you to merge conflicting resources in different jars (for instance xml contained in Spring jars).  

```xml
<!-- 2º Create uber-jar and solve spring conflicts -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>${version.plugin.shade}</version>
            <configuration>
                <filters>
                    <filter>
                        <artifact>*:*</artifact>
                        <excludes>
                            <exclude>META-INF/*.SF</exclude>
                            <exclude>META-INF/*.DSA</exclude>
                            <exclude>META-INF/*.RSA</exclude>
                        </excludes>
                    </filter>
                </filters>
            </configuration>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                    <configuration>
                        <transformers>
                            <transformer implementation="org.apache.maven.plugins.shade.resource.AppendingTransformer">
                                <resource>META-INF/spring.handlers</resource>
                            </transformer>
                            <transformer implementation="org.apache.maven.plugins.shade.resource.AppendingTransformer">
                                <resource>META-INF/spring.schemas</resource>
                            </transformer>
                            <transformer implementation="org.apache.maven.plugins.shade.resource.AppendingTransformer">
                                <resource>META-INF/spring.tooling</resource>
                            </transformer>
                        </transformers>
                    </configuration>
                </execution>
            </executions>
        </plugin>
```

That will make us our executable jar with dependencies. At this point, if you test it on the console with `java -jar executable-app.jar` it should work as expected. If it doesn't, there's probably a resource conflict you need to solve, or a missing dependency in the pom. Once you solve that obstacle, the rest is easy.

**The order you declare the plugins in the pom file is important!** Use the numbers in the comments as a guide or check the [example pom file](https://github.com/kfgodel/executable-java/blob/master/pom.xml).  

### Executable app packaging
The last piece of the puzzle is packaging your app in the container. To do so, we will need to add two more steps. One to unpack the original container, and one to repack the container with your app as final result.

```xml
        <!-- Unpack the container as binary dependency -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-dependency-plugin</artifactId>
            <version>${version.plugin.dependency}</version>
            <executions>
                <execution>
                    <id>copy-dependency</id>
                    <phase>compile</phase>
                    <goals>
                        <goal>unpack</goal>
                    </goals>
                    <configuration>
                        <artifactItems>
                            <artifactItem>
                                <groupId>ar.com.kfgodel</groupId>
                                <artifactId>executable-container</artifactId>
                                <version>0.1-SNAPSHOT</version>
                                <type>zip</type>
                                <overWrite>true</overWrite>
                                <outputDirectory>target/unpacked</outputDirectory>
                            </artifactItem>
                        </artifactItems>
                    </configuration>
                </execution>
            </executions>
        </plugin>
```
This step will happen on the *compile phase* in order to guarantee that is unpacked when the *package phase* starts.  
So when the *package phase* start it will generate the executable jar, it will put all the dependencies in with the shade plugin, and finally:

```xml
        <!-- 3º Repackage the container with the final app jar -->
        <plugin>
            <artifactId>maven-assembly-plugin</artifactId>
            <version>${version.plugin.assembly}</version>
            <executions>
                <execution>
                    <id>generate-assembly</id>
                    <phase>package</phase>
                    <goals>
                        <goal>single</goal>
                    </goals>
                </execution>
            </executions>
            <configuration>
                <descriptors>
                    <descriptor>src/assembly/descriptor.xml</descriptor>
                </descriptors>
                <finalName>${project.artifactId}</finalName>
                <appendAssemblyId>false</appendAssemblyId>
                <outputDirectory>target</outputDirectory>
            </configuration>
        </plugin>
``` 
For this final step to work, you need to include the descriptor file `src/assembly/descriptor.xml` that tells the plugin how you want the zip file.

```xml
<?xml version="1.0" encoding="UTF-8"?>

<assembly xmlns="http://maven.apache.org/plugins/maven-assembly-plugin/assembly/1.1.2" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/plugins/maven-assembly-plugin/assembly/1.1.2 http://maven.apache.org/xsd/assembly-1.1.2.xsd">

    <id>zip-package</id>

    <formats>
        <format>zip</format>
    </formats>

    <!-- Include the app name as a root folder inside the zip file -->
    <includeBaseDirectory>true</includeBaseDirectory>

    <fileSets>
        <fileSet>
            <directory>target/unpacked</directory>
            <outputDirectory></outputDirectory>
            <includes>
                <include>**/*</include>
            </includes>
            <excludes>
                <exclude>app/executable-app.jar</exclude>
            </excludes>
        </fileSet>
        <!-- Replace the example app with our own -->
        <fileSet>
            <directory>target</directory>
            <outputDirectory>app</outputDirectory>
            <includes>
                <include>executable-app.jar</include>
            </includes>
        </fileSet>
    </fileSets>
</assembly>
```

Oh, I almost forgot. I'm using these versions for the plugins:
```xml
  <properties>
    <project.java.source>1.8</project.java.source>
    <project.java.target>1.8</project.java.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    
    <version.plugin.compiler>3.1</version.plugin.compiler>
    <version.plugin.jar>2.4</version.plugin.jar>
    <version.plugin.source>2.2.1</version.plugin.source>
    <version.plugin.assembly>2.5.3</version.plugin.assembly>
    <version.plugin.shade>2.3</version.plugin.shade>
    <version.plugin.dependency>2.10</version.plugin.dependency>

    <version.slf4j>1.7.6</version.slf4j>
    <version.logback>1.1.1</version.logback>

  </properties>
```

Check the [example pom file](https://github.com/kfgodel/executable-java/blob/master/pom.xml) to compare with yours if it doesen't work.

## End result

> mvn package  

If everything went according to plan you should have at least two artifacts on your target directory
```
-rw-rw-r--  1 kfgodel kfgodel  738632 feb 17 11:55 executable-app.jar
-rw-rw-r--  1 kfgodel kfgodel 3947116 feb 17 11:55 executable-java.zip
```

I usually use the zip file for the first intallation, and the jar file for replacing with new versions.

Check that everything worked by unziping the file on any folder and then:
> bin/wrapper.sh console  

(if you are on linux, mac)

> cd bin  

> Wrapper.bat  

(if you are on windows)

See [running as a service](https://github.com/kfgodel/executable-java-container/wiki/Running-as-a-service) if you need help on installing the app as a service in your platform