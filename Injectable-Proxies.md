TODO:
- `Selene.provide` with `ProxyProperty.of()`
- `@Proxy` types
  - `@Proxy.Target` methods
- Phases
- Return value overwriting
- Method overwriting
- DI

Until this class is ready, both examples below provide the same functionality through different means:
### Global proxying
```java
Selene.provide(FileManager.class);
```
Combined with the proxy below:
```java
@Proxy(FileManager.class)
public class FileManagerProxy {
    @Proxy.Target
    public Path getDataFile(@Instance FileManager instance, Class<?> extension, String name) {
        return instance.getConfigFile(extension, name);
    }
}
```
### Request specific proxying
```java
Method getDataFile = FileManager.class.getDeclaredMethod("getDataFile", Extension.class, String.class);
Selene.provide(FileManager.class, ProxyProperty.of(FileManager.class, getDataFile, (instance, args) -> {
    Extension extension = (Extension) args[0];
    String file = (String) args[1];
    return getConfigFile(extension, file);
});
```