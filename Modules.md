Selene is designed as a framework providing developers the ability to easily extend on functionality provided by the framework. To allow easy integration with Selene, you can write modules.

## Creating modules
Selene makes use of annotations to register modules. To create an module you can simple annotate it using the `@Module` annotation. This annotation requires several parameters so Selene can register your module, all of which can be manually defined. By default all parameters are generated.

- The ID of your module, this should always be unique.
- The name of your module. Does not need to be unique.
- Any dependencies required by the module. These should be in the form of a package name. e.g. `org.dockbox.anotherproject`.

For example, the default integrated module in Selene (which provides language and debugging commands) does not require NMS, has not dependencies besides Selene itself, and does not indicate the version directly.
```java
@Module(
        id = "selene",
        name = "Selene",
        // There are no dependencies to indicate
)
public class SeleneModule { ... }
```
The module ID and name can automatically be generated from the class name if no explicit values are provided. For example the module below will result in the same metadata as the example above.
```java
@Module
public class SeleneModule { ... }
```

## Automated functionality
To allow modules to be easily usable without producing boilerplate code, all modules are automatically registered as event listeners and scanned for command methods. Command methods include both in-game commands and Discord commands.  
Additionally, any classes in the same package (or child packages of) the module will be registered as event listeners.

# Integrated modules
Integrated modulescome packaged with any implementation of Selene. These modulesinclude functionality which provides default behavior for Selene. They are developed in the [modules](https://github.com/GuusLieben/Selene/tree/selene-main/modules) project inside Selene, where they are isolated from any implementation specific code.  
These modules usually provide commands for integration with specific parts of the framework, such as the I18N & I10N API.