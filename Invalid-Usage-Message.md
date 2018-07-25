If you have the following command:
```java
@Command(label = "!bulkDelete", description = "Deletes some messages.", usage = "!bulkDelete (Amount)")
public void commandHandler(IMessage message, Long amount) {
    if (amount == null) amount = (long) 5; // If no amount parameter was provided, set to a default of 5.
    MessageHistory history = message.getChannel().getMessageHistory(amount.intValue());
    List<IMessage> messages = Arrays.asList(history.asArray());
    message.getChannel().bulkDelete(messages);
}
```
And the user types "!bulkDelete", the command will be invalid. This is because amount is not an optional property. When this happens, dcf4j will send the user a message saying "Invalid usage! Usage: %USAGE%", where %USAGE% is the usage supplied when creating the command annotation.

The invalid usage message can also be customized by using `commandDispatcher.setUsageMessage(message);`, where commandDispatcher is your CommandDispatcher object that you used to activate your commands.

If a user calls a command and it passes all of dcf4j's checks to make sure its valid, then the command can manually tell dcf4j that the command-call was not valid. This is very easy to do. Simply set the return type of your command to boolean, then return true of false, return false if the call was not valid, and true if it was. Like so:
```java
@Command(label = "!bulkDelete", description = "Deletes some messages.", usage = "!bulkDelete (Amount)")
public boolean commandHandler(IMessage message, Long amount) {
    if(amount == 7) return false; //Will send user "Invalid usage. Usage: !bulkDelete (Amount)"
    if (amount == null) amount = (long) 5; // If no amount parameter was provided, set to a default of 5.
    MessageHistory history = message.getChannel().getMessageHistory(amount.intValue());
    List<IMessage> messages = Arrays.asList(history.asArray());
    message.getChannel().bulkDelete(messages);
    return true; //Does nothing.
}
```