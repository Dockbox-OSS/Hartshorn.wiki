# Persistent data models
## Persistent models
### Motivation
Currently the quality of persisting complex types like `Item` and `Text` is questionable at best. They typically do not hold information in a human-readable format, and instead store either binary or external data which should not be exposed.  
Additionally, the `Text` type has several `Action`s, one of which requires a `Consumer` which cannot currently be serialised properly using the existing solutions.  

### Solution
While it is possible to 'simply' create models for these types and store those instead, this will lead to a high level of duplications based on specifications for each use. To resolve this, these types get a associated `PersistentModel` which has a strict contract to be associated to a specific type. For example the `Item` contract and the associated `PersistentItemModel`:
```java
public interface Item extends ... PersistentCapable<PersistentItemModel> { ... }
public class PersistentItemModel implements PersistentModel<Item> { ... }
```
The `PersistentCapable` interface requires the capable type to provide the `Class` instance of the model, and a method to convert the complex type to the persistent model. The `PersistentModel` is quite the same, providing the `Class` instance of the complex type, and a method to convert the model back to a complex type. _Convention for this is to provide `this` to the model, and let the model populate itself` while deconstructing, and let the model re-construct the type instance_.  

Any type extending `PersistentCapable` will automatically be (de)serialised) using its `PersistentModel` by the existing `FileManager`s.

## Abstract configuration
### Motivation
Commonly configuration types will need to be populated from a pre-existing file. Commonly this is performed as follows:
- Create nullable `XConfiguration` field (in a module)
- Provide `FileManager` instance
- Obtain configuration file `Path`
- Read from the configuration file, and assign to the nullable field

This leads to a high level of duplication, as this is a common action for several modules.

### Solution
The `AbstractConfiguration` type takes care of all of these steps during the construction phase of the instance. It automatically tracks a `FileManager` instance which is used to read the provided `Path` values into a copy of itself. This however leads to two instances, there are several solutions to this issue:
- Store the collected instance as a local field and use that to proxy methods
  - Pros: definitive
  - Cons: high overhead and complex (expensive)
- Add a `transfer` method, which is to be implemented by the implementing type
  - Pros: simple and low overhead
  - Cons: high maintenance, every time a field is added new logic needs to be added
- Dynamically copy field values
  - Pros: simple, easy to maintain
  - Cons: all fields are transferred, causing potentially unwanted behavior

I chose the third solution, dynamically copying field values. However the issue of unwanted fields being copied remained. To resolve this fields can be annotated with `@Extract` indicating whether to skip or keep the field value. The default behavior for a type can be indicated by annotating the type with the same annotation. For example:
```java
@Extract(Behavior.KEEP)
public class XConfiguration extends AbstractConfiguration {
    
    @Inject
    @Extract(Behavior.SKIP)
    private IntegratedModule module;

    private String keptValue;
}
```

To ensure injected fields (e.g. the `FileManager`) are available when constructing, this process does not use the native constructor and instead uses `InjectableType` to call `actionsEnabling` in which the instance is populated.