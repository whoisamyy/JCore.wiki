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
***
## Beginning of work
To create any plugin you need to have its class that will inherit ru.whoisamyy.api.plugins.Plugin:
```java
package example.plugin;

import ru.whoisamyy.api.plugins.Plugin;
import ru.whoisamyy.api.plugins.Version;

public class ExamplePlugin extends Plugin {
    public ExamplePlugin(String name) {
        super(name);
    }

    public ExamplePlugin(String name, String version, int priority) {
        super(name, version, priority);
    }

    public ExamplePlugin(String name, Version version, int priority) {
        super(name, version, priority);
    }

    @Override
    public void initialize() {

    }
}
```

Probably you may need _event listeners_. To add them, you will need to create a method annotated with @EventListener:
```java
    @EventListener(endpointName = EndpointName.LIKE)
    public void exampleListener(@EndpointParameter(parameterName = "accountID") Integer accountID,
                                @EndpointParameter(parameterName = "like") boolean isLike,
                                @EndpointParameter(parameterName = "type") int type,
                                @EndpointParameter(parameterName = "itemID") int id) {
        try {
            String accountName = Account.map(accountID).getUsername();
            ItemType itemType = ItemType.getLikeType(type);
        if (accountName != null)
            log(accountName+" "+(isLike?"liked":"disliked")+" "+(itemType.name())+" with id "+id);
        else
            log("Someone "+(isLike?"liked":"disliked")+" "+(itemType.name())+" with id "+id);
        } catch (InvalidValueException e) {
            throw new RuntimeException(e);
        }
    }
```
Or you can do this:
```java
    @Override
    public void initialize() {
        onEvent(LikeEvent.class, (event) -> {
            Integer accountID = (Integer) event.eventParameters.get("accountID");
            int type = (int) event.eventParameters.get("type");
            boolean isLike = (boolean) event.eventParameters.get("like");
            int id = (int) event.eventParameters.get("itemID");

            try {
                String accountName = Account.map(accountID).getUsername();
                ItemType itemType = ItemType.getLikeType(type);
                if (accountName != null)
                    log(accountName+" "+(isLike?"liked":"disliked")+" "+(itemType.name())+" with id "+id);
                else
                    log("Someone "+(isLike?"liked":"disliked")+" "+(itemType.name())+" with id "+id);
            } catch (InvalidValueException e) {
                throw new RuntimeException(e);
            }
        });
    }
```
As you can see, the first method, by adding the @EventListener annotation, is inconvenient to use because of the required @EventParameter annotation for method parameters. When the second one provides an easier way to declare an event listener, but not the most convenient access to the passed event parameters.


***
