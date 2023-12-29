# Get started
Starting process is the same as with usual Java plugins so no guide here.
# Creating plugin

To create any plugin in kotlin you need:
1. Create a kotlin class file, that will inherit _Plugin_ 
    ```kotlin
    class ExampleKotlinPlugin : Plugin {}
    ```
2. Create constructors for your class
    ```kotlin
    class ExampleKotlinPlugin : Plugin {
        constructor(name: String) : super(name)
        constructor(name: String, version: Version, priority: Int) : super(name, version, priority)
        constructor(name: String, version: String, priority: Int) : super(name, version, priority)
    }
    ```
3. Implement method(s)
    ```kotlin
    class ExampleKotlinPlugin : Plugin {
        constructor(name: String) : super(name)
        constructor(name: String, version: Version, priority: Int) : super(name, version, priority)
        constructor(name: String, version: String, priority: Int) : super(name, version, priority)

        override fun initialize() {}
    }
    ```
## Adding _Event Listeners_
Unfortunately, the creation of _Event Listeners_ via the _On Event_ method is not supported for kotlin right now (probably because of kotlin compiler and it's way to compile lambdas). So use _@EventListener()_ annotation instead:

```kotlin
@EventListener(endpointName = EndpointName.COMMENTS_UPLOAD)
fun exampleCommentUploadListener(
    @EndpointParameter(parameterName = "userName") userName: String,
    @EndpointParameter(parameterName = "comment") comment: String,
    @EndpointParameter(parameterName = "levelID") levelID: Int
) {
    log("this is event listener kotlin method!!")
    log("$userName left a comment on level ${Level.map(levelID).levelName}: $comment")
}
```

## Creating console commands
To create any follow these steps
1. Create Kotlin class file (in this example this will be GetModsListConsoleCommand)
    ```kotlin
    class GetModsListConsoleCommand : AbstractConsoleCommand() {}
    ```
2. Add command handler and properties if needed
    ```kotlin
    class GetModsListConsoleCommand : AbstractConsoleCommand() {
        private val logger: Logger = LogManager.getLogger(this.javaClass)

        //In a good way, you need to return a string value, but in order not to 
        //complicate the code, we will log the values directly in the handler
        @ConsoleCommand(name = "getMods", help = "gets mods")
        fun getMods () {
            Account.getAccountsHashtable().forEach { _,y -> if (y.mod!=ModType.NO_MOD) logger.info(y.username)}
        }
    }
    ```

# Testing your plugin
First, you need to compile your plugin to .jar and then move it to `../core/plugins`.
Then you should be able to run your core in console and trigger events.
![output](https://media.discordapp.net/attachments/893592920597360641/1190334143821783070/image.png?ex=65a16c0f&is=658ef70f&hm=9b6252849a9703523cd7e41564bd5f7e6c399e029b968a10a90aa331822a5509&=&format=webp&quality=lossless)

And/or write command
![command output](https://media.discordapp.net/attachments/893592920597360641/1190334179532099685/image.png?ex=65a16c17&is=658ef717&hm=18b9854e9cacef6b180302fe69bad038434e1fc9b59bcc4a227483358c8f2aec&=&format=webp&quality=lossless)