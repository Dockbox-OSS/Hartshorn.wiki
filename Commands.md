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
Additionally it is possible to parse arguments into more advanced types: `RemainingString`, `Enum`, `Language`, `Extension`, `User`, `Mask`, `Pattern`, `List`, `Location`, `Map`, `Player`, `Resource`, `World`, `WorldEditBlock`. These types are further explained later in this document.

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

# Argument converters
Argument converters allow for additional control of the Command API interaction. To create custom converters and argument data types, you can create a instance of `ArgumentConverter<T>`, `T` being the resulting data type. The `AbstractArgumentConverter` takes care of key handling and automatically registers the converter to the registry. To manually register a converter, use `ArgumentConverterRegistry.registerConverter`.  

To easily create custom converters, the `CommandValueConverter<T>` can be used. This type uses only the value of a command argument and offers it to a given converter `Function<String, Exceptional<T>>`. This also takes care of suggestion provisions by accepting a optional `Function<String, Collection<String>>` which also takes the value of a command argument, and returns any valid suggestions to be shown to the user when they press [tab].  

To ensure your types get registered, you need to register your class to be instantiated during early init phases so the added converter types are validated during command processing. To do so, annotated your class with `@ArgumentProvider`. Note that this class will be instantiated and should thus only contain pre-init functionality.
```java
@ArgumentProvider(responsibleExtension = MyExtension.class)
public final class CustomArgumentConverters {
    
    public static final ArgumentConverter<MyCustomType> CUSTOM = new CommandValueConverter<>(
        MyCustomType.class,
        in -> /* .. converter logic .. */ out,
        in -> /* .. suggestion logic .. */ out,
        "custom", "mycustomtype"
    );

}
```

# CommandContext
To provide all information required to succesfully handle command execution, all context is passed into the executing method. The context provides information about:
- The command itself (usage)
- Present arguments and flags
- The command source
- (If the source is Locatable) the location of the source
- The permissions required

Additionally it allows developers to parse or convert arguments and flags using a variety of powerful methods.

## Argument parsing
In the command usage you can define the types of arguments. Selene automatically parses these objects for you in the background, allowing you to easily obtain your instance using the following:
```java
ctx.getArgument("targetPlayer", Player.class);
```
Sometimes, however, it may be necessary to perform additional parsing on the type. This can be done using any implementation of `AbstractTypeArgumentParser`. All default types as mentioned in the command usage chapter have a dedicated parser available in [Selene Common](https://github.com/GuusLieben/Selene/tree/master/selene-common/src/main/kotlin/org/dockbox/selene/core/impl/command/parse).

Implementing a new parser is as easy as extending `AbstractTypeArgumentParser`, as seen in the examples below. In both examples we create a simple UUID parser.  

**Kotlin**
```kt
class UUIDArgumentParser : AbstractTypeArgumentParser<UUID>() {

    override fun parse(commandValue: CommandValue<String>): Optional<UUID> {
        val value = commandValue.value
        if (value == "") return Optional.of(UUIDUtil.empty)

        return try {
            Optional.of(UUID.fromString(value))
        } catch (e: IllegalArgumentException) {
            Optional.of(UUIDUtil.empty)
        }
    }
}
```
**Java**
```java
public class UUIDArgumentParser extends AbstractTypeArgumentParser<UUID> {
    
    @NotNull
    @Override
    public Optional<UUID> parse(@NotNull CommandValue<String> commandValue) {
        String value = commandValue.getValue();
        if (value == "") return Optional.of(UUIDUtil.INSTANCE.getEmpty());
        
        try {
            return Optional.of(UUID.fromString(value));
        } catch (IllegalArgumentException e) {
            return Optional.of(UUIDUtil.INSTANCE.getEmpty());
        }
    }
}
```

## TryCreate
Sometimes it may be useful to directly convert a set of command arguments into a data structure. This can be done dynamically using `ctx.tryCreate`. The fields in a given data structure are injected based on their name in two different ways:
- **If the field type is equal to the argument type**: The value is directly assigned
- **If the field type is different from the argument type**: The value is converted to a string value, and a converter lookup is performed. Custom converters will work here as well. 

For certain types you can assign additional rules. For numeral types, lists, and maps you can annotate the field with `@MinMax`. For numbers this indicates the minimum and maximum values, if the value exceeds either constraint it is reset to the nearest matching rule (e.g. constraint `0-50`, with a value of `67` resets to `50`. For example:
```java
public class SimpleDataStructure {

    @MinMax(min = 0, max = 50)
    private int numberArg;
}
```

Additionally, it is possible to define the delimiter for maps and lists using the `@Split` annotation. Map delimiters indicate the delimiter between entries. The delimiter between key and value is always `=`. The delimiter defaults to `,`. A non-annotated map argument would like something along the lines of `key1=value1,key2=value2`. If we'd like to change the comma to for example a `@` symbol, we could use the following:
```java
public class SimpleDataStructure {

    @MinMax(min = 0, max = 50)
    @Split(delimiter = '@')
    private List<String> listArg;
}
```

Additionally, if the field is annotated with `@FromSource` and is one of the following types; `Player`, `World`, `Location`, `CommandSource`, the value will be assigned based on the source of the command. Location and World are snapshots of the player's location at the time of executing the command.

Once your data structure is prepared, simply use `ctx.tryCreate(SimpleDataStructure.class)`. This returns a `Exceptional<T>`, providing any potential exceptions if the type could not be constructed.

## Source information
Besides providing the `CommandSource` in the method arguments, it is also saved in the context. The `CommandSource` is always present, if the source is also a instance of `Locatable` a snapshot of its location (`World` and `Location`) are stored as well. Locations are snapshots to ensure location data does not change while the command is being performed (for example if the player moved or teleported).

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