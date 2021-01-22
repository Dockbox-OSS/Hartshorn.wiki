Sometimes it may be useful to override methods, or hook into specific phases of a method. To offer this ability, Selene provides several ways of proxying into any type provided through [injection](https://github.com/GuusLieben/Selene/wiki/Injection). 

## Provision based
The most common use-case of proxying will be through provision-based instances. Meaning the proxy is only applied to a single provisioned instance. Creating a proxied instance, you can pass a `ProxyProperty` into `Selene.provide`.
```java
Method getDataFile = FileManager.class.getDeclaredMethod("getDataFile", Extension.class);
ProxyProperty proxyProp = ProxyProperty.of(FileManager.class, getDataFile, (instance, args) -> {
    Extension extension = (Extension) args[0];
    return instance.getConfigFile(extension);
});
FileManager proxiedFilemanager = Selene.provide(FileManager.class, proxyProp);
```
In this example we redirect any calls to `FileManager#getDataFile(Extension)` to `FileManager#getConfigFile(Extension)`. By providing the method to proxy, all calls to that method are automatically proxied to our function. The function accepts two parameters, `instance` and `args`. `instance` is the underlying delegated instance of `FileManager`. `args` is a `Object[]` providing the arguments of the original method in the same order, this makes it so they can safely be selected and cast to.

## Global proxies
It is also possible to create global proxies, which will always be applied to any type provided through Selene. This is done by creating proxy classes.
A proxy class is any concrete class annotated with `@Proxy`. Proxy classes cannot be abstract, and cannot be interfaces.  
The `@Proxy` annotation takes the `Class` of the type to proxy.
```java
@Proxy(FileManager.class)
public final class FileManagerProxy { ... }
```
By default, methods in proxy classes are ignored by the bootstrapper. To create a proxy method, it needs to be annotated with `@Proxy.Target`. Proxy methods are expected to carry the same parameter types, in the same order, as their target method. However it is possible to add one parameter, the instance of the delegated type. This parameter should be the first parameter, and should be annotated with `@Instance`
```java
@Proxy.Target
public Path getDataFile(Extension extension) {
    // .. Oh no! I can't call `FileManager#getConfigFile`
}
```
```java
@Proxy.Target
public Path getDataFile(@Instance FileManager instance, Extension extension) {
    return instance.getConfigFile(extension);
}
```
Proxy classes offer more control over phases than provision-based proxies. By default the entire method is overwritten, while it is possible to use the instance to call the delegated method before or after any custom logic, it is often easier and more readable to use target `Phase`s. To do so, you can add `at = Phase.PHASE`. The supported phases are: `HEAD`, `OVERWRITE`, and `TAIL`. `OVERWRITE` is the default behavior of a proxy, overwriting the delegated method. `HEAD` executes before the delegated method is called, even if it is overwritten. `TAIL` executes after the delegated method is called, even if it is overwritten.  

By targeting specific phases, it's possible to ensure certain logic still needs to be-, or has already been executed. In both it is also still possible to overwrite the return value of the delegated method.
```java
@Proxy.Target(at = Phase.HEAD)
public Path getDataFile(Extension extension) {
    Selene.log().info("Data file for " extension.id() + " requested!");
    return null;
}
```
However, this method returns null and overwrites the default return value of the method, unless it is overwritten. To avoid this, it is possible to make any proxy method `void`. By default this will return null automatically, to prevent this you can set `overwrite` to false.
```java
@Proxy.Target(at = Phase.HEAD, overwrite = false)
public void getDataFile(Extension extension) {
    Selene.log().info("Data file for " extension.id() + " requested!");
}

@Proxy.Target
public Path getDataFile(@Instance FileManager instance, Extension extension) {
    return instance.getConfigFile(extension);
}
```
While it is possible to create multiple proxies for the same method, what if we have two proxy methods targeting `HEAD` and `TAIL`. Neither will require the instance, and thus have the same method name, parameters, making them ambiguous. To allow for this behavior, you can provide the name of the target method in `method`. The parameters cannot change.
```java
@Proxy.Target(at = Phase.HEAD, overwrite = false, method = "getDataFile")
public void getDataFileHead(Extension extension) {
    Selene.log().info("Data file for " extension.id() + " requested!");
}

@Proxy.Target(at = Phase.TAIL, overwrite = false, method = "getDataFile")
public void getDataFileTail(@Instance FileManager instance, Extension extension) {
    Selene.log().info("Returning data file for " + extension.id());
}
```
Finally it is also possible to create multiple proxy methods for the same method at the same phase. If the same method is proxied by another proxy class, you may need your proxy to be called before the other proxies. This can be done by indicating a priority on your proxy method. By default the proxy priority is `10`. The lower the number, the earlier it will be actived.

```java
@Proxy.Target(at = Phase.HEAD, overwrite = false, method = "getDataFile", priority = 5)
public void getDataFileHeadFirst(Extension extension) {
    Selene.log().info("Data file for " extension.id() + " requested, logging from the first proxy method!");
}

@Proxy.Target(at = Phase.HEAD, overwrite = false, method = "getDataFile", priority = 6)
public void getDataFileHeadSecond(Extension extension) {
    Selene.log().info("Data file for " extension.id() + " requested, logging from the second proxy method!");
}
```