### Welcome to the dcf4j wiki!

Before getting started, make sure you have installed the latest release of dcf4j and Discord4J.

This is a simple 'Ping!' command, done with dcf4j.
```java
public class PingCommand {
    @Command(label = "!ping", description = "Pings your pong.", usage = "!ping")
    public void handlePing(IMessage message) {
        message.getChannel().sendMessage("Pong!");
    }
}
```
All commands' first parameter in dcf4j must be an IMessage.

Before any of your commands will work, you have the register them, this can be done with the CommandDispatcher class, as shown below:

```java
IDiscordClient client = BUILD DISCORD CLIENT HERE;

CommandDispatcher dispatcher = new CommandDispatcher(client);
dispatcher.registerCommands(new PingCommand()); // The ping command will not activate until this is done
```

More info on how to build the discord client at [Discord4J](https://github.com/Discord4J/Discord4J).

These are the basics of command building, but dcf4j has many more features to offer, explore the wiki to find out how to use them!

