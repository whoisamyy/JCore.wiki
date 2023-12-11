# Plugin
## Introduction
A plugin is a way of interacting with data sent to the server. It can be used to implement your own request processing logic, or for simple logging.
***
## Creation
First, you need to create the project and import last version of [plugin](https://github.com/whoisamyy/JCore/releases/download/alpha-0.0.2/plugin-0.0.2.jar).
- If you are using gradle
    - ```kotlin
        implementation("io.github.whoisamyy:core:0.0.3-release")
      ```

- If you are using maven
    - ```xml
        <dependency>
            <groupId>io.github.whoisamyy</groupId>
            <artifactId>core</artifactId>
            <version>0.0.3-release</version>
        </dependency>
      ```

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
