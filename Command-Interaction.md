# Confirmation
Certain commands may require confirmation before being performed, because the action performed cannot (easily) be reverted. To add a confirmation requirement to a command, add `requireConfirm = true` to the `@Command` annotation.  

Commands awaiting confirmation are stored indefinitely, until the command source performs a new command requiring confirmation. The command source automatically receives a confirmation message when confirmation is required. If the command source is not a instance of `Identifiable` the command is always directly executed.  

To programmatically confirm commands, use `CommandBus#confirmLastCommand`, providing the `UUID` of the command source. For example:
```java
Selene.getInstance(CommandBus.class).confirmLastCommand(src.getUniqueId());
```

# Cooldown
For certain commands it can be desirable to ensure the player can only perform the command once every `n` amount of time. This can be done by specifying the cooldown duration and time unit in the `@Command` annotation. For example, if we want to allow the command source to execute a given command only once every 10 minutes, we can use the following:
```java
@Command(aliases = "demo", usage = "demo", cooldownDuration = 10, cooldownUnit = ChronoUnit.MINUTES)
public void demoCommand(MessageReceiver src, CommandContext ctx) {
    // ...
}
```