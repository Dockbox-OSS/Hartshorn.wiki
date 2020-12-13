To allow easy translations and consistent styling for all messages visible to players, Selene includes a easily extendible internationalization (I18N) and localization (L10N) framework. This framework allows you to use and define messages as resources.

# Resources
Resources hold the translated value of the message they provide, serving as a dictionary. Translated messages can be obtained the same way for any resource (integrated and custom) using `#getValue()`, where you provide either the `Player` it will be sent to, the `Language` you wish to translate to, or neither. If no arguments are provided, it will return the translation for the default language as defined in Selene's global configuration. If a translation doesn't exist, it will return the default value as defined in the definition of the resource.

```java
ResourceEntry sampleMessage = ...

// Providing the target player
Player targetPlayer = ...
String message = sampleMessage.getValue(targetPlayer);

// Providing a specific language
Language lang = Language.EN_US;
String message = sampleMessage.getValue(lang);

// Providing no arguments, making the resource use the default translation
String message = sampleMessage.getValue();
```

# Integrated resources
Integrated resources define common words, sentences, and styles which occur internally within Selene. These resources can be repurposed when sending messages to players, or when extending on functionality. These are typically only added if they are used for internal purposes.

# Custom resources
## Registration
Creating custom registrations is made as easy as possible. First you need to register a resource class by annotating it with `@Resources`, this allows Selene to collect all known resources during init phases so they can be added to the language configuration file. `@Resources` requires one argument, which is the class of the extension responsible for the resources. For example:
```java
@Resources(responsibleExtension = IntegratedServerExtension.class)
public class IntegratedServerResources {
    /* .. */
}
```

Inside these classes the resources should be `static`. The visibility modifier, and `final` modifier can be whichever is preferred. Resources require the default translation, in case none is configured, and the key for the resource. The key is used by the configuration to identify the resource no matter the set value. Resources can be defined easily as follows:
```java
static ResourceEntry CUSTOM_RESOURCE = new Resource("Default value", "custom.resource");
```