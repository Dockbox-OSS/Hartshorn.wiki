Since Java 1.8 introduced the `Optional<T>` type, null safe operations can more easily be enforced by returning this type instead of a nullable value.  
However sometimes it is useful for developers to know why a certain value was not returned (absent), usually this is because of an exception inside a method.

To resolve this, Selene introduces the `Exceptional<T>` type. It is designed similar to `Optional<T>`, with the addition of it being able to store a `Throwable` alongside any value.  
This allows you to get more information about why a value was absent, so you can inform the player of this in a human readable way.

Using the `Exceptional<T>` is similar to the usage of `Optional<T>`. Some examples are illustrated below.


You can wrap an existing Optional<T> by using .ofOptional
```java
Optional<String> optional = null;
Exceptional<String> exceptional = Exceptional.ofOptional(optional);
```

You can use suppliers to obtain values directly. Any Throwables thrown inside this supplier are automatically captured.
```java
Exceptional<String> exceptional = Exceptional.ofSupplier(() -> {
    // ...
    return "Exceptionals are awesome!";
});
```

You can create an exception using .of. This method takes either both a value and a Throwable, only the value, or only a Throwable
```java
Exceptional<String> exceptional = Exceptional.of("Value", new UnsupportedOperationException()); // Both value and error are present
Exceptional<String> exceptional = Exceptional.of("Value"); // Value is present, error is not
Exceptional<String> exceptional = Exceptional.of(new UnsupportedOperationException()); // Error is present, value is not
```

Similar to how you check if a value is present, you can use .errorPresent() to see if a Throwable type is present
```java
boolean isErrorPresent = exceptional.errorPresent();
```

You can get the Throwable inside the Exceptional<T> by using .getError()
```java
Throwable throwable = exceptional.getError();
```

Similar to how you can perform certain actions on value presence, you can use .ifErrorPresent()
```java
exceptional.ifErrorPresent(error -> {
    // ...
});
```

If you want to direct the error to the method calling yours, you can use .rethrow()
```java
exceptional.rethrow();
```

It is also possible to get a value or rethrow the throwable in a chain
```java
String o = exceptional.rethrow().get();
```

Exceptionals return their instance after a presence supplier. This way you can chain value and error checks.
```java
exceptional.ifPresent(value -> {
    // ...
}).ifErrorPresent(error -> {
    // ...
});
```

If you want to perform a certain action if a value is present, and rethrow if a Throwable is present, you can chain .ifPresent() and .rethrow()
```java
exceptional.ifPresent(value -> {
    // ...
}).rethrow();
```

You can also check if a value is absent, and provide a Runnable to use if it is
```java
boolean isAbsent = exceptional.isAbsent();
exceptional.ifAbsent(() -> {
    // ...
});
```

If you want to check if an error is absent, you can use .ifErrorAbsent()
```java
exceptional.ifErrorAbsent(() -> {
    // ...
});
```

Like the .ifErrorPresent() method, .ifAbsent() and .ifErrorAbsent() can also be chained
```java
exceptional.ifPresent(value -> {
    // ...
}).ifAbsent(() -> {
    // ...
}).ifErrorPresent(error -> {
    // ...
}).ifErrorAbsent(() -> {
    // ...
});
```