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
Player player = ctx.get("targetPlayer");
String message = ctx.get("message");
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
