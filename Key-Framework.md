Selene offers two ways of manipulating object values through extensions outside of their native getters/setters. This can be especially useful when adding functionality to a type without changing the type implementation itself. There are two types of keys; `Key<K, A>`, a dynamic and non-persistent key which can apply complex data structures to a type, and `PersistentDataKey<T>`, a stricter yet persistent key which can apply only types which can be stored at a low level (often NBT or similar implementations)

# Non-persistent keys
The `Key<K, A>` type is a completely dynamic key which projects its behavior onto the implementation of the key, instead of the type it is applied to. The default implementation of the key supports only projected getter/setter implementations, however `RemovableKey<K, A>` also adds the option for a remover implementation.

Non-persistent keys can only apply to the type their constraint accepts, this type is set by the `K` argument. Additionally, only values within the constraint of type argument `A` can be applied.

## Transactions
When using keys on types, it is possible the key is rejected when being set. Unlike `KeyHolder.get(Key)`, which returns a `Exceptional<T>` holding the potential value, setters typically return `void`. As exceptions are typically handled internally (see 'Creating non-persistent keys') it may be relevant to return these if relevant. This is where `TransactionResult` comes in. A `TransactionResult` is either the `success()` instance, which is derived from a constant, or provides a `ResourceEntry`. If the transaction fails, the provided `ResourceEntry` should be passed directly to a `CommandSource`, or be handled as a exception.

## Creating non-persistent keys
There are no explicit implementations of neither `Key` nor `RemovableKey`, instead you can use `SeleneUtils.dynamicKeyOf` to create a key from a given getter, setter, and if applicable remover. There are additional methods which allow you to more safely handle getter and setter behavior, for all methods the remover is optional.
| Method                    | Setter                                     | Getter                                                                               |
|---------------------------|--------------------------------------------|--------------------------------------------------------------------------------------|
| `dynamicKeyOf`              | Defaults to `TransactionResult.success()`  | Implementation should wrap in `Exceptional`. Exceptions should be handled.           |
| `checkedDynamicKeyOf`       | Implementation decides `TransactionResult` | Implementation should wrap in `Exceptional`                                          |
| `unsafeDynamicKeyOf`        | Defaults to `TransactionResult.success()`  | Automatically wrapped in `Exceptional`. Exceptions can be ignored by implementation. |
| `unsafeCheckedDynamicKeyOf` | Implementation decides `TransactionResult` | Automatically wrapped in `Exceptional`. Exceptions can be ignored by implementation. |

## Usage
Keys can be applied through two different approaches; through the `Key` instance, or through the `KeyHolder`. The advantage of the `KeyHolder` approach is that exceptions are handled automatically and allow types to perform additional logic for certain keys. 
```java
final Key<KeyHolderType, String> key = /* ... */;
KeyHolderType type = /* ... */;
type.set(key, "Custom value");

type.get(key); // Returns "Custom value"
```

However, if this would be the only way of using the `Key`, it would be impossible to apply keys to types which do not implement `KeyHolder`. Therefore it is also possible to use the `Key` directly to handle get/set(/remover) behavior.
```java
final Key<NonKeyHolderType, String> key = /* ... */;
NonKeyHolderType type = /* ... */;
type.set(key, "Custom value"); // Fails at compile time
key.set(type, "Custom value");

key.get(type); // Returns "Custom value"
```

**Note**: If a target type implements `KeyHolder` the convention is to always use `type.set(key, value)` over `key.set(type, value)`.

# Persistent keys
## Difference from Key<K, A>
The `PersistentDataKey<T>` type is different from the pre-existing `Key<K, A>` type in several ways. First and foremost, `PersistentDataKey<T>` does not define its getter and setter behavior directly, and instead projects this behavior on the `PersistentDataHolder`. Instead, the `PersistentDataKey<T>` acts as a identifier of data. A easy way to look at this behavior is as follows:
- A `Key<K, A>` is a pre-defined quick-access key which affects API-defined functionality
- A `PersistentDataKey<T>` is a dynamic access key which can provide and obtain data outside of Selene's API

As a `PersistentDataKey<T>` represents custom data added to a object, it is required to provide the identifier of the `@Extension` responsible for the creation of the key. Additionally, a key identifier, key name, and key data type are expected to be provided.

## Creating custom keys
To easily allow the creation of keys, `SeleneUtils.persistentKeyOf()` provides a quick method of creating a key from a given `Class<T>` type, the name of the key, and the `@Extension` responsible for the key. The ID is then automatically generated in the `extension_id:key_name` format, the name is converted to snake-case.

By default, three pre-defined data key types are provided for `String`, `Integer`, and `Double` as these will likely be most commonly used. Each of these types provides a `of(name, extension)` method which generated a new key instance. `SeleneUtils.persistentKeyOf()` prefers these types first, and only creates a custom `TypedPersistentDataKey<T>` if no pre-defined key type is present. The types supported by the key system are: `boolean`, `byte`, `short`, `int`, `long`, `float`, `double`, `string`, `byte[]`, `int[]`, and `long[]`. `List`s and `Map`s containing these types are supported.  
_(Tip: Using dynamic types and not sure if your class is accepted? Use `SeleneUtils.isNbtSupportedType(Class<?>)`)_

## Usage
Taking a basic example inspired by #74, we want to bind a command to execute to a `Item<?>`. If the player performs an action, we then want to obtain the command (if present) and make the player execute the command. First however, we need to define our key:
```java
public static class SampleExtension {
    @Inject
    private Extension extension;
    public PersistentDataKey<String> TOOL_COMMAND = StringPersistentDataType.of("Bound Command", this.extension);
}
```
Now that our key is defined, we want to set a command to be executed to a given item:
```java
Item<?> item = ...
item.set(TOOL_COMMAND, "/selene");
````
And finally, if the player performs an action, we want to obtain the command and execute it if a command was defined:
```java
@Listener
public void onPlayerAction(PlayerActionEvent event, @Getter("getPlayer") Player player) {
    item.get(TOOL_COMMAND).ifPresent(player::execute);
}
```