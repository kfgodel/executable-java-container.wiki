This page describes how to use the executable container, as a standalone program in which you deploy your apps.

# Install the container
[Download the latest release](https://github.com/kfgodel/executable-java-container/releases) and unzip it in your desired location. (I will use `/usr/local/executable-container/` in this tutorial)

Test that it works on your platform:
> /usr/local/executable-container/bin/wrapper.sh console  

(for linux)  

> c:\executable-container\bin\Wrapper.bat  

 (for windows)

# Create an executable uber-jar
To deploy your application in the container you will need a single executable jar, that also includes all the dependencies. [Check the other tutorial](https://github.com/kfgodel/executable-java-container/wiki/Using-the-container-as-a-maven-dependency#generating-a-single-jar-with-everything) on how to do this.  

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