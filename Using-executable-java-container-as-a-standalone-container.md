This page describes how to use the executable container, as a standalone program in which you deploy your apps.  
(A java installation is required as pre-requisite)

# Install the container
[Download the latest release](https://github.com/kfgodel/executable-java-container/releases) and unzip it in your desired location. (I will use `/usr/local/executable-container/` in this tutorial)

Test that it works on your platform:
> /usr/local/executable-container/bin/wrapper.sh console  

(for linux)  

> c:\executable-container\bin\Wrapper.bat  

 (for windows)

You should see something similar to this from the test app:  
```
Running Executable java container...
wrapper  | --> Wrapper Started as Console
wrapper  | Java Service Wrapper Community Edition 64-bit 3.5.25
wrapper  |   Copyright (C) 1999-2014 Tanuki Software, Ltd. All Rights Reserved.
wrapper  |     http://wrapper.tanukisoftware.com
wrapper  | 
wrapper  | Launching a JVM...
jvm 1    | WrapperManager: Initializing...
jvm 1    | (         337) [WrapperJarAppMain   ] INFO  Example app - Replace this application jar with your own in app/executable-app.jar                                        | at ar.com.kfgodel.executablejava.ExecutableMain(ExecutableMain.java:17) [2015-02-17 17:41:47,415]
jvm 1    | (         341) [WrapperJarAppMain   ] INFO  Started example app                                                                                                       | at ar.com.kfgodel.executablejava.ExecutableMain(ExecutableMain.java:27) [2015-02-17 17:41:47,419]
jvm 1    | (         341) [WrapperJarAppMain   ] INFO  Press 'r' to restart the hosting JVM. Anything else to end the app                                                        | at ar.com.kfgodel.executablejava.ExecutableMain(ExecutableMain.java:28) [2015-02-17 17:41:47,419]

```



# Create an executable uber-jar
To deploy your application in the container you will need a single executable jar, also including all your dependencies. [Check the other tutorial](https://github.com/kfgodel/executable-java-container/wiki/Using-the-container-as-a-maven-dependency#generating-a-single-jar-with-everything) on how to do this.  

Once you have a single jar that's executable, you need to rename it to *executable-app.jar* to be deployable.  
Check that's it's deployable with the following command:  
> java -jar executable-app.jar

You should see your code running.

# Deploy your app
Replace the example app jar in `executable-container\app\executable-app.jar`, with your own. (remember that you cannot change the name of the jar).

Then test it to see if it works:
> /usr/local/executable-container/bin/wrapper.sh console  

(for linux)  

> c:\executable-container\bin\Wrapper.bat  

 (for windows)

To run your application as a service [check the instructions here](https://github.com/kfgodel/executable-java-container/wiki/Running-as-a-service).