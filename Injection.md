Selene allows for easy dependency injection based on Google's [Guice](https://github.com/google/guice). In general, dependencies are injected in four different ways:
- When instantiating a Extension
- When instantiating a class with Extension data
- When injecting members into a specific type
- When obtaining a platform defined binding

## Available bindings
Selene uses a combination of several instance and binding based injector modules. These modules are displayed in the table below.
| Inject Module                                                  	| Available Bindings                                                                 	|
|----------------------------------------------------------------	|------------------------------------------------------------------------------------	|
| Selene Logging                                                 	| ExceptionHelper<br>Logger                                                          	|
| Selene Extensions                                              	| ExtensionManager<br>IntegratedExtension                                            	|
| Selene Utilities                                               	| DiscordUtils<br>ConstructionUtils<br>ThreadUtils                                   	|
| Selene Buses                                                   	| CommandBus<br>EventBus                                                             	|
| Selene Services                                                	| PlayerStorageService<br>WorldStorageService<br>BroadcastService<br>ResourceService 	|
| Selene Configs                                                 	| ConfigurateManager<br>GlobalConfig                                                 	|
| Extension _(specific to a extension **class**)_                	| Logger<br>@Extension<br>ExtensionContext<br>instance (late)                        	|
| Platform _(specific to, and provided by, a specific platform)_ 	| Differs per platform, available bindings are visible in startup information dump   	|

It is also possible to define custom class bindings using `Selene#bindUtility`.
```java
SeleneUtils.INJECT.bindUtility(ICustomThing.class, CustomThing.class);
```

## Global bindings
Global bindings provide utilities, services, and buses which are internally defined within Selene. These instances can be obtained easily using `SeleneUtils.INJECT.getInstance(UtilityClass.class)`, `UtilityClass` being the utility, service, or bus you wish to use.

## Extension based injection
### Extension construction
Extensions are instantiated through Guice, meaning that all global and early extension bindings are available. Late extension bindings (such as the Extension instance) and platform bindings are not available during this stage.

### Secondary class construction
Occassionally, a utility class may need access to the instance of a extension. To avoid developers from using `public static final` instances (see [this article on StackOverflow](https://stackoverflow.com/questions/7026507/why-are-static-variables-considered-evil)). To allow quick access to the instance, Selene offers extension-specific instances through `Selene#getInstance`.

Using the following example as our utility class, we can use `#getInstance` to instantiate this class safely. All global, platform, and extension specific bindings are available at this stage.
```java
public class ExtensionUtility {
    
    @Inject
    DemoExtension extension;
    
    // ...
}
```
```java
// Using the extension instance
SeleneUtils.INJECT.getInstance(ExtensionUtility.class, this);

// Using the extension class, useful when calling the construction through another class
SeleneUtils.INJECT.getInstance(ExtensionUtility.class, DemoExtension.class);
```

## Injecting members
To allow late injection of members, for example when a type needs to be instantiated using a specific method, it is also possible to inject all global, platform, and extension specific bindings. The extension is optional.
```java
// Injecting without extension specific bindings
SeleneUtils.INJECT.injectMembers(utilityInstance);

// Injecting with extension specific bindings, accepts either the instance or class of the extension
SeleneUtils.INJECT.injectMembers(utilityInstance, DemoExtension.class);
```

## Platform bindings
Platform bindings allow for additional bindings which can be used by platform specific extensions. When developing Selene extensions you should never expect these bindings to be present!

## Additional properties
Sometimes it's useful to pass properties into a instance early on, however not all implementations may need or respect these properties. To allow this either way, it is possible for implementations to have `InjectorProperty<T>` members which hold a key and value of type `T`. If these are present the properties can be injected into fields or constructor parameters as usual.  
Additionally, it is possible for a implementation to implement `InjectableType`, adding the `stateEnabling(InjectorProperty<T>...)` method. This method allows for after-early injection. It also adds the `canEnable` method, which returns either true or false. This method should commonly be used as verification that a type is ready to enable. A type can for example still be busy constructing asynchronously, making it so it cannot enable yet.

### Annotation mocking
Sometimes it is relevant to be able to mimick a value annotated with a binding annotation (e.g. `@Inject`). Typically this is not directly possible when requesting types dynamically. To enable developers to mimick annotations, provide a `AnnotationProperty`. For example when requesting a `FileManager` for bulk operations, we'll want to request a implementation which is capable of this action:
```java
FileManager bulkManager = SeleneUtils.INJECT.getInstance(FileManager.class, AnnotationProperty.of(Bulk.class));
```