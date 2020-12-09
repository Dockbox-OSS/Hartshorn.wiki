TODO: Generic inventory API, Item manipulation, g/s Key (`Key<K, A>` system

# Custom data
## Difference from Key<K, A>
The `PersistentDataKey<T>` type is different from the pre-existing `Key<K, A>` type in several ways. First and foremost, `PersistentDataKey<T>` does not define its getter and setter behavior directly, and instead projects this behavior on the `PersistentDataHolder`. Instead, the `PersistentDataKey<T>` acts as a identifier of data. A easy way to look at this behavior is as follows:
- A `Key<K, A>` is a pre-defined quick-access key which affects API-defined functionality
- A `PersistentDataKey<T>` is a dynamic access key which can provide and obtain data outside of Selene's API

As a `PersistentDataKey<T>` represents custom data added to a object, it is required to provide the identifier of the `@Extension` responsible for the creation of the key. Additionally, a key identifier, key name, and key data type are expected to be provided.

## Creating custom keys
It can often be useful to add custom NBT data to items a player is holding, either to use it as a wand or to use it for persistence. To allow this Selene offers a simple and powerful data key system.

To easily allow the creation of keys with custom data types, `SeleneUtils.dataKeyOf()` provides a quick method of creating a key from a given `Class<T>` type, the name of the key, and the `@Extension` responsible for the key. The ID is then automatically generated in the `extension_id:key_name` format, the name is converted to snake-case.

By default, three pre-defined data key types are provided for `String`, `Integer`, and `Double` as these will likely be most commonly used. Each of these types provides a `of(name, extension)` method which generated a new key instance. `SeleneUtils.dataKeyOf()` prefers these types first, and only creates a custom `TypedPersistentDataKey<T>` if no pre-defined key type is present. The types supported by the key system are: `boolean`, `byte`, `short`, `int`, `long`, `float`, `double`, `string`, `byte[]`, `int[]`, and `long[]`. `List`s and `Map`s containing these types are supported.

## Usage
Taking a basic example inspired by #74, we want to bind a command to execute to a `Item<?>`. If the player performs an action, we then want to obtain the command (if present) and make the player execute the command. First however, we need to define our key:
```java
public static class SampleExtension {
    @Inject
    private Extension extension;
    public PersistentDataKey<String> TOOL_COMMAND = `StringPersistentDataType.of("Bound Command", this.extension);
}
```
Now that our key is defined, we want to set a command to be executed to a given item:
```java
Item<?> item = ...
item.set(TOOL_COMMAND, "/selene");
````
And finally, if the player performs a action, we want to obtain the command and execute it if a command was defined:
```java
public void onPlayerAction(Player player) {
    item.get(TOOL_COMMAND).ifPresent(player::execute);
}
```