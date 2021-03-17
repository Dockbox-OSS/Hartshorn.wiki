# Argument converters
Argument converters allow for additional control of the Command API interaction. To create custom converters and argument data types, you can create a instance of `ArgumentConverter<T>`, `T` being the resulting data type. The `AbstractArgumentConverter` takes care of key handling and automatically registers the converter to the registry. To manually register a converter, use `ArgumentConverterRegistry.registerConverter`.  

To easily create custom converters, the `CommandValueConverter<T>` can be used. This type uses only the value of a command argument and offers it to a given converter `Function<String, Exceptional<T>>`. This also takes care of suggestion provisions by accepting a optional `Function<String, Collection<String>>` which also takes the value of a command argument, and returns any valid suggestions to be shown to the user when they press [tab].  

To ensure your types get registered, you need to register your class to be instantiated during early init phases so the added converter types are validated during command processing. To do so, annotated your class with `@ArgumentProvider`. Note that this class will be instantiated and should thus only contain pre-init functionality.
```java
@ArgumentProvider(module = MyModule.class)
public final class CustomArgumentConverters {
    
    public static final ArgumentConverter<MyCustomType> CUSTOM = new CommandValueConverter<>(
        MyCustomType.class,
        in -> /* .. converter logic .. */ out,
        in -> /* .. suggestion logic .. */ out,
        "custom", "mycustomtype"
    );

}
```

# Custom parameters
__(Module: Command Parameters)__  
In Selene it is possible to use a automatically detectable annotation for command types, `@CustomParameter`. When a type is annotated with this annotation, its constructor(s) could be used to create an instance which can then be passed into the command executor.  
```java
@CustomParameter("shape")
public class Shape {
    public Shape(String name, int sides) { ... }
}
```

### Argument patterns
This lead to the discussion on how to define arguments with multiple values. The agreement was to offer flexibility here, allowing developers to implement their own patterns. However, a default behavior is also present to ensure ease-of-use. The default behavior is based on WorldEdit's `HashtagPatternParser`. It takes the name of the pattern, prefixed by a #, followed by any argument values contained in `[]`. Using the above example of `Shape`, the argument would be constructed as `#shape[square][4]`, where the first argument (`square`) is the name, and the second (`4`) indicates the number of sides.  

The argument pattern can be set by providing the `pattern` value in the `@CustomParameter` annotation:
```java
@CustomParameter(value = "shape", pattern = HashtagParameterPattern.class)
public class Shape { ... }
```

### Variable argument lengths / optional arguments
While the default behavior is to look up a single available constructor, it may occur a developer also needs a secondary constructor for internal use, or they may wish to have two argument constructors. To resolve this it is possible to annotate a constructor with `@ParameterConstruction`, indicating it can be used for construction. This is only required when there is more than one constructor present in the class.  
Each constructor can then carry a different amount of parameters, one limitation however is that two annotated constructors cannot have the same amount of parameters, due to the absence of known types when constructing the argument instance.
```java
@ParameterConstruction
public Shape(int sides) {
    this.name = sides + "-sided shape";
    this.sides = sides;
}

@ParameterConstruction
public Shape(String name, int sides) {
    this.name = name;
    this.sides = sides;
}
```
The above example can then be used as:
- `#pattern[square][4]` which produces `Shape{name='square', sides=4}`
- `#pattern[6]` which produces `Shape{name='6-sided shape', sides=6}`