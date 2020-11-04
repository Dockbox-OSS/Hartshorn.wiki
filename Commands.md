Selene offers a advanced command framework which allows you to easily define custom commands with complex argument abilities. This includes the definition of command methods and types, a complete command context holding information about the executed command, support for all supported sources, automatic argument/flag parsing, argument conversion, and more.

# Defining commands
Commands can easily be defined by annotating a method or type with `@Command`, providing the required information in the annotation. The only required arguments for the annotation are the aliases, and the usage of the command. The aliases are expected to be either a single `String`, or a `String[]` containing the different aliases.

## Defining command usage
The usage declares the command, the arguments, flags, and supported data types. The usage syntax is similar to the common Minecraft output of `/help`.
- Required argument: `<Argument>`
- Optional argument: `[Argument]`
- Flags without arguments: `-f`, `--flag`
- Flags with arguments: `-f Value`, `--flag Value`
It is also possible to define optional groups, containing only required arguments. For example when defining patterns, let's say we wish to implement a teleport command to teleport to either a player, or teleport the player to a specific position. We can then use the following as usage: `/tp <playername> [<x> <y> <z>]`.

To make this process even easier, the command framework is able to automatically parse arguments into the following 'simple' types: `Boolean`, `Char`, `Double`, `Float`, `Integer`, `Long`, `Short`, `UUID`.  
Additionally it is possible to parse arguments into more advanced types: `RemainingString`, `Enum`, `Language`, `Extension`, `User`, `Vector`, `Mask`, `Pattern`, `List`, `Location`, `Map`, `Player`, `Resource`, `World`, `WorldEditBlock`. These types are further explained later in this document.

## Registering commands
If a command method is inside a extension type it will automatically be registered to the Command bus. If it is in another class, you'll need to register it to the Command bus manually by providing either a instance of that class or the `Class<T>` type, as seen in the code below:
```java
Class<T> commandHolder = ...
CommandBus cb = getInstance(CommandBus.class);
cb.register(commandHolder);

// or

T commandHolderType = ...
CommandBus cb = getInstance(CommandBus.class);
cb.register(commandHolderType);
```

## Single method commands
To create a simple command without sub-commands, you can annotate any method with `@Command`.

## Type commands
Type commands allow you to create sub-commands easily. This is done my defining a parent command by annotating the type itself with `@Command`. Any method inside the type, annotated with `@Command` will then be registered as child commands. A special thing to note here is that you will _not_ have to define the parent command alias in the method commands. A example of this can be seen in the code below:
```java
@Command(aliases = {"cmd", "command"}, usage = "cmd")
public class SampleMethodHolder {

    @Command(aliases = "child", usage = "child <argument>")
    public void childCommand(CommandSource src, CommandContext ctx) {
        ...
    }
}
```
You may also want to perform a specific action for the parent command, to do so annotate a method with `@Command` leaving the aliases argument empty. The usage can still be filled in case you wish to use arguments there. A example of this can be seen in the code below:
```java
@Command(aliases = {"cmd", "command"}, usage = "cmd")
public class SampleMethodHolder {

    @Command(aliases = "", usage = "[argument]")
    public void parentCommand(CommandSource src, CommandContext ctx) {
        ...
    }

    @Command(aliases = "child", usage = "child <argument>")
    public void childCommand(CommandSource src, CommandContext ctx) {
        ...
    }
}
```
It is also possible to have single commands inside command types. This can be done by setting the `single` attribute of the `@Command` annotation to `true`.

## Permissions
Commands will often require permissions to be performed. These can easily be defined in the `@Command` annotation, by providing a value for `permission` or `permissionKey`. `permission` will only take predefined `Permission` values as defined [here](https://github.com/GuusLieben/Selene/blob/master/selene-core/src/main/kotlin/org/dockbox/selene/core/i18n/permissions/Permission.kt). If you wish to use custom permissions which are not defined there, you can instead use the `permissionKey` attribute, providing the permission key as a `String` value.
```java
@Command(aliases = "cmd", usage = "cmd <argument>", permission = Permission.GLOBAL_BYPASS)
public void commandRequiringBypassPermission(CommandSource src) {
    ...
}
```
```java
@Command(aliases = "cmd", usage = "cmd <argument>", permissionKey = "extension.permission")
public void commandRequiringCustomPermission(CommandSource src) {
    ...
}
```

# CommandContext
## Argument parsing

## Argument conversion

## Custom parsers

## Source information

# Confirmation

# Cooldown

# Argument converters
## Argument suggestions

## Type converters

CommandBus usage
- @Command annotation
    - For types (parent) and methods (sub)
    - For single methods
    - Context
        - Flags
        - Argument/flag types
    - Method arguments
        - CommandSource, Console, & Player
        - Context
- CommandContext
    - Automatic argument/flag parsing
    - tryCreate
    - Custom parsers
    - Source information