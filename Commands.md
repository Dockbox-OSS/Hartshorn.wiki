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
Argument converters allow for additional control of the Command API interaction, they are automatically registered to the command registry. Converters require a `Class` argument, indicating the type they convert to. And a `String` key value, indicating the type key which can be used in the `usage` argument of `@Command`. Several default implementations exist: 
- `ConstantArgumentConverter`, which directly suggests a non-changing list of values (enum values) and allows to easily set a default value in case a conversion cannot be performed.
- `ParserArgumentConverter`, which uses a `AbstractTypeArgumentParser` to convert the raw argument into the correct type.
- `SimpleArgumentConverter`, which requires a function accepting the raw argument to suggest and convert arguments.
- `SourceAwareArgumentConverter`, similar to the `SimpleArgumentconverter`, but it also takes in the `CommandSource`.

## Argument suggestions
It can often be useful to provide the user with additional information about available options when executing a command. This can be done in the form of 'suggestions'. These are shown to the user when they 'tab-complete' their command (<=1.12) or visually displayed to them as a list (>=1.13). This can be done by implementing `ArgumentConverter<T>`'s `getSuggestions`. This method accepts the `CommandSource` (if present) and the current `String` value the user has already typed. With this information you can return either a constant list (for example if you wish to display enum values) or a dynamic list (based on the information the user already entered).

## Type converters
As well as allowing for suggestions, it is also possible to convert raw `String` arguments to a given type. This can be done by implementing `ArgumentConverter<T>`'s `convert` method. This method, like `getSuggestions`, accepts the `CommandSource` and the `String` value of the argument. This can then be converted in any way possible, and returned as a `Exceptional` instance.

## Type converter registry
The Command API uses the `ArgumentConverterRegistry` when collecting type converters. To register custom converters early on instead of using them on the `CommandContext`, you can add it to the registry using `ArgumentConverterRegistry#registerConverter`. The default converters are pre-defined and do not have to be re-added. It is important to note that while multiple keys can be used for the same converter, the keys have the be globally unique. When registering custom types ensure either your key is unique due to the object it converts, or is prefixed by the id of your extension (e.g. `myExtensionUniqueId`).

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