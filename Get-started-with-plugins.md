## Beginning of work
To create any plugin you need to have its class that will inherit ru.whoisamyy.api.plugins.Plugin:
```java
package example.plugin;

import ru.whoisamyy.api.plugins.Plugin;
import ru.whoisamyy.api.plugins.Version;

@PluginClass(isMainClass = true, pluginName = "example-plugin")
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
## Testing
1. To test your plugin you need to compile and import it first, see how to do it [here](https://github.com/whoisamyy/JCore/wiki/Creating-plugin#compiling)
2. Then you need to create .exe of the Geometry Dash with your server link, you can use [this](https://github.com/Masaddox/GDEXE-PathsRipper) for example.
3. The game will need to trigger the necessary events. In this case: like something (level or comment). Output should look like this:
    - ![output](https://media.discordapp.net/attachments/893592920597360641/1178796781782442105/image.png?ex=6577730d&is=6564fe0d&hm=b0e0515992625407269b06515cc7aea386f1a81ed8c14bc5f8aad63550581c7b&=&format=webp)
