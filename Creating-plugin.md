# Plugin
## Introduction
A plugin is a way of interacting with data sent to the server. It can be used to implement your own request processing logic, or for simple logging.
***
## Creation
First, you need to create the project and import last version of [plugin](https://github.com/whoisamyy/JCore/releases/download/alpha-0.0.2/plugin-0.0.2.jar).
- If you are using gradle
    - Add to your build.gradle file <br> `implementation(files("C:/path/to/plugin.jar"))`
- If you are using maven
    - ```xml
        <dependency>
            <groupId>ru.whoisamyy</groupId>
            <artifactId>api</artifactId>
            <version>0.0.2-RELEASE</version> <!--Last version of plugin.jar-->
            <scope>system</scope>
            <systemPath>C:/path/to/plugin.jar</systemPath>
        </dependency>
        <dependency>
            <groupId>ru.whoisamyy</groupId>
            <artifactId>core</artifactId>
            <version>0.0.2-RELEASE</version> <!--Last version of plugin.jar-->
            <scope>system</scope>
            <systemPath>C:/path/to/plugin.jar</systemPath>
        </dependency>
      ```
###### there are some problems with importing .core, but you are unlikely to need it to create a plugin

## Compiling
For gradle: 
* `gradle jar` <br>

For maven:
* `mvn jar`

## Importing plugin
### Step 1
This step is extremely easy. It is enough just to transfer the plugin file to core/plugins and run the kernel (core.jar).
### Step 2
Make sure that your plugin has been downloaded by checking the log for the presence of the package name of your plugin. If there is one, it means that the plugin has been loaded.
### Step 3
Enjoy because it somehow works (without critical bugs)
