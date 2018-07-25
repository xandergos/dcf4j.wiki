One unique tool in this command framework is the @Optional annotation. The annotations denotes as being optional, which means users do not have to supply an argument for it. If users do not supply an argument for an optional parameter, the parameter will be passed as `null`. Here's an example of a command with optional parameters:

``` java
@Command(label = "!bulkDelete", description = "Deletes some messages.", usage = "!bulkDelete (Amount)")
public void commandHandler(IMessage message, @Optional Long amount) {
    if (amount == null) amount = (long) 5; // If no amount parameter was provided, set to a default of 5.
    MessageHistory history = message.getChannel().getMessageHistory(amount.intValue());
    List<IMessage> messages = Arrays.asList(history.asArray());
    message.getChannel().bulkDelete(messages);
}
```

Because the `Optional` annotation is here, users have the choice of supplying an argument for `amount`. If they don't, a null value will be passed, if they do, their value will be passed.

###### NOTE: You may not have a required parameter after an optional parameter.