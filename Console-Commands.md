# Adding and creating console commands
## Creating 
Sometimes, to facilitate administration, it is necessary to test some innovations or systems in the console. There are console commands for such cases. Let's look at the process of creating them: 

- Creating the class of console command 
```java
package example.plugin;

import ru.whoisamyy.api.console.AbstractConsoleCommand;

//here we just extending AbstractConsoleCommand that handles command initialization and invocation for us
public class ExampleConsoleCommand extends AbstractConsoleCommand {}
```
Now we have created a class that will contain the logic of executing the command

- Implementing logic
```java
package example.plugin;

import ru.whoisamyy.api.console.AbstractConsoleCommand;
import ru.whoisamyy.api.gd.objects.Account;
import ru.whoisamyy.api.plugins.annotations.ConsoleCommand;

public class ExampleConsoleCommand extends AbstractConsoleCommand {
    //we created method getUserName, annotated with @ConsoleCommand
    @ConsoleCommand(name = "getPlayerName", help = "example command")
    public String getUserName(int userID) {
        return Account.map(userID).getUsername();
    }
}

```
Here we create the `GetUserName` method with the `int userID` parameter, containing the logic of our new console command. 
It is important to note that this method is identified by `@ConsoleCommand` with the parameters: `name = "getPlayerName"` and `help = "example command"`. This is needed to mark method as command executor, so we can use it later

- Registering a command
```java
public void initialize() {
        onEvent(LikeEvent.class, (event) -> {...});

        //registering command
        registerConsoleCommand(ExampleConsoleCommand.class);
    }
```
It's simple: we add the `Plugin::registerConsoleCommand()` method to `ExamplePlugin::initialize()`, and pass either the `ExampleConsoleCommand` instance or a reference to the class as a parameter (`ExampleConsoleCommand.class`)

Now we can compile plugin and try to call our new command:
![output](https://media.discordapp.net/attachments/893592920597360641/1183164980984545430/image.png?ex=65875741&is=6574e241&hm=9385b655ff100a2922bd570b3a8a18db030dea78eaa03a53ddd8576a4aabf25e&=&format=webp&quality=lossless)

You can also do it using kotlin. More about it [here](https://github.com/whoisamyy/JCore/wiki/Making-plugins-with-Kotlin)