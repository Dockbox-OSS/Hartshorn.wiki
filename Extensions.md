# Extensions
DarwinServer is designed as a framework providing developers the ability to easily extend on functionality provided by the framework. To allow easy integration with DarwinServer, you can write extensions in two different ways; _integrated_ and _external_.
Both get access to the same functionality, but carry minor differences in the way they are developed.

## Creating extensions
DarwinServer makes use of annotations to register extensions. To create an extension you can simple annotate it using the `@Extension` annotation. This annotation requires several parameters so DarwinServer can register your extension.

### Required information
- The ID of your extension, this should always be unique.
- The name and description of your extension. These do not need to be unique.
- The names of the authors of the extension. These can be in either a human readable format or a username.

### Optional information
- The url at which your extension is developed. This is usually a GitHub repository. 
- The version of your extension
- Any dependencies required by the extension. These should be in the form of a package name. e.g. `org.dockbox.anotherproject`.
- An indication of whether or not your extension requires NMS access. This may not be present on all platforms, this ensures your extension is disabled in case a platform does not support it.

For example, the default integrated extension in DarwinServer (which provides language and debugging commands) does not require NMS, has not dependencies besides DarwinServer itself, and does not indicate the version directly.
```java
@Extension(
        id = "darwinserver",
        name = "Darwin Server",
        description = "Integrated features of DarwinServer",
        authors = {"GuusLieben"},
        url = "https://github.com/GuusLieben/DarwinServer"
        // There are no dependencies to indicate
        // There is no specific version
        // NMS requirement defaults to false
)
```

## Integrated extensions
Integrated extensions come packaged with any implementation of DarwinServer. These extensions include functionality which provides default behavior for DarwinServer. They are developed in the [extensions](https://github.com/GuusLieben/DarwinServer/tree/master/extensions/src/main/java/org/dockbox/darwin/integrated) project inside DarwinServer, where they are isolated from any implementation specific code.  
These extensions usually provide commands for integration with specific parts of the framework, such as the I18N & I10N API.

## External extensions
External extensions are developed separately from DarwinServer. These usually provide functionality which may not be required for all platform implementations. 

### Platform integration 
_This approach is not recommended and should only be used when you're 100% sure an extension will not be cross-platform_.  
Because these extensions are developed separately, and are therefore not isolated from implementation specific code, it is possible to use platform code. When using this approach make sure not to design your extension as a plugin for the platform used.  
DarwinServer registers itself as a plugin for the platform being used, and will provide a singleton instance of this plugin which can be used when a plugin instance is required. The example below illustrates how this can be done for Sponge. 
Here the extension is registered and loaded by DarwinServer, but registers additional listeners for Sponge events. Rather than providing itself, it provides `Server.getServer()` as the plugin instance.
```java
@Extension(id = "external", name = "External Extension", description = "Sample extension", authors = {"GuusLieben"})
public class ExternalExtension {
    
    @Listener
    public void onServerStarted(ServerEvent.Started event) {
        Sponge.getEventManager().registerListener(Server.getServer(), new ExternalSpongeListener());
    }
    
}

```

## Automated functionality
To allow extensions to be easily usable without producing boilerplate code, all extensions are automatically registered as event listeners and scanned for command methods. Command methods include both in-game commands and Discord commands.  
Additionally, any classes in the same package (or child packages of) the extension will be registered as event listeners.