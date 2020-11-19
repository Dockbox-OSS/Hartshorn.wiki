Selene offers a advanced event framework which allows you to easily listen to, define, filter, and manipulate events with a focus on extensibility. This includes the ability to process event arguments before a listener is invoked, defining custom events, filtering event values, and more.

## Listening to events
You can easily listen for events by annotating a method with `@Listener`, providing the event to listen to in any of the parameters of the method. It is also possible to use multiple event parameters, in which case the listener method will be invoked for each matching event.
```java
@Listener
public void onEvent(Event event, SecondaryEvent secondEvent) { ... }
```

### External events
With Selene's event framework it is also possible to listen for external events. Listening to external events is as easy as using the external event as a parameter in your listener method. Currently only WorldEdit events are supported, and future extension-support is planned. Filtering is also not currently supported for external events.

### Asynchronous handling
Certain listeners may be performing large operations. To avoid having to manually run the listener task asynchronously, you can annotate the listener method with `@AsyncEvent`. This will use Selene's Thread Utilities to directly invoke the method asynchronously.

## Cancellable/non-cancellable events
Some events have behavior which can be cancelled, making it so the action is never performed. This can for example occur on chat messages, by cancelling the event the chat message will never be sent.
Any event implementing `Cancellable` is able to be cancelled using `setCancelled(true|false)`, and the cancellable state can be checked using `isCancelled()`. If the event mirrors a platform event, Selene automatically attempts to cancel the platform event once all internal listeners are done.

## Event filtering
Often it can be useful to filter out specific events early on, making it so your listener is only executed if a set of conditions is met. Selene offers two powerful annotations for this purpose specifically.
- `@IsCancelled`: Indicates whether or not to call a event depending on it's cancelled state (if the event is a instance of `Cancellable`). There are three options: `TRUE` which only calls the listener if the event is cancelled, `FALSE` which only calls the listener if the event is _not_ cancelled (default), and `UNDEFINED` which calls the listener in either case.
```java
@Listener
@IsCancelled(Tristate.TRUE) // Only called if event.isCancelled() is true
public void onEvent(Cancellable event) { ... }
```  
```java
@Listener
@IsCancelled(Tristate.FALSE) // Only called if event.isCancelled() is false
public void onEvent(Cancellable event) { ... }
```  
```java
@Listener
@IsCancelled(Tristate.UNDEFINED) // Called whether event.isCancelled() is true or false
public void onEvent(Cancellable event) { ... }
```
<hr>  

- `@Filter` (repeatable in `@Filters`): Indicates whether or not to call an event based on a given filter. A filter includes the parameter to perform a filter on, the `FilterType` to use, and the `value` it should match. 
Only applies if a event is an instance of `Filterable`. Any event implementing `Filterable` can provide a list of supported `param`s and `FilterTypes`. It is up to the event to indicate the exact filter implementation based on the information provided.
```kt
class ObjectConstructedEvent<T>(val type: Class<T>, val instance: T) : Event, Filterable {

    fun getTypeName(): String = type.canonicalName

    override fun isApplicable(filter: Filter): Boolean {
        return when (filter.type) {
            FilterTypes.EQUALS -> {
                filter.target == type || filter.value == type.canonicalName
            }
            else -> false
        }
    }

    override fun acceptedFilters(): List<FilterTypes> {
        return SeleneUtils.asUnmodifiableList(FilterTypes.EQUALS)
    }

    override fun acceptedParams(): List<String> {
        return SeleneUtils.asUnmodifiableList("type", "target", "class")
    }
}
```
```java
@Listener
@Filter(param = "target", target = Player.class)
public void onObjectConstructed(ObjectConstructedEvent<?> event) { ... }
```

## Parameter filtering
Method filters are able to perform a great bulk of filtering early on, but depend on the information provided by the event. Often it can be useful to avoid having to perform several null-checks, getters, etc. For this purpose Selene offers the ability to annotate parameters of event listeners, with the additional ability to provide custom annotation processors. By default Selene offers several annotations and associated processors for common purposes.

- `@Getter`: Tries to obtain the value of a given (getter) method, or `null` for any parameter but `event`.  By default this will not override any pre-existing value unless `overrideExisting` is set to `true`.
```java
@Listener
public void onEvent(Event event, @Getter("getValue") String value) { ... }
```
<hr>  

- `@SkipIf`: Skips the event listener if the given parameter is one of the possible types (`null`, `zero`, or `empty`).  
```java
@Listener
public void onEvent(Event event, @Getter("getValue") @SkipIf(Type.NULL) String value) { ... }
```
<hr>  

- `@WrapSafe`: Wraps the parameter in a `Exceptional<T>` instance, unless the parameter is the event.
```java
@Listener
public void onEvent(Event event, @Getter("getValue") @WrapSafe Exceptional<String> value) { ... }
```
<hr>  

- `@UnwrapOrSkip`: Attempts to unwrap the instance if it is a `Optional<T>` or a `Exceptional<T>`. If a value is not present the event listener is skipped.
```java
public void onEvent(Event event, @Getter("getExceptionalValue") @UnwrapOrSkip String value) { ... }
```
<hr>

- `@Provided`: Tries to get the instance of the type through `Selene.getInstance`, unless the parameter is already provided as a event or getter. Supports extension-specific injected types if the listener is a extension and no `value` is provided. If `value` is provided, and is a extension, the provided class is offered as the extension. By default this will not override any pre-existing value unless `overrideExisting` is set to `true`.
```java
@Listener
public void onEvent(Event event, @Provided CommandBus bus) { ... }
```  
```java
@Listener
public void onEvent(Event event, @Provided(MyExtension.class) Extension extension) { ... }
```

### Extending annotation processors
As mentioned, extensions are able to provide custom annotation processors. This can be done by first creating a custom annotation, of which the retention policy makes the annotation available at runtime, and targets parameters:
```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.PARAMETER)
public @interface TransformString {
    boolean uppercase();
}
```

After creating a annotation to use, you can create a implementation of `AbstractEventParamProcessor<A>`, where `A` is the generic type of your annotation. Taking our `TransformString`, say we want to transform only `String` objects to uppercase or lowercase, depending on the setting of `uppercase()`. If the object is not a `String`, we want to cancel our listener from being invoked.

```java
public class TransformStringProcessor extends AbstractEventParamProcessor<TransformString> {
    @Override
    public @NotNull Class<TransformString> getAnnotationClass() {
        return TransformString.class;
    }

    @Override
    public @Nullable Object process(Object object, TransformString annotation, Event event, Parameter parameter, IWrapper wrapper) throws SkipEventException {
        if (object instanceof String) {
            return annotation.uppercase() ? ((String) object).toUpperCase() : ((String) object).toLowerCase();
        }
        // If we throw SkipEventException, it is an indication to the event bus that this listener does not meet our expectation, and thus we do not want to invoke it (thus, skip it).
        throw new SkipEventException();
    }
}
```

## Creating custom events
While Selene offers a great amount of useful events on its own, extensions provide new functionality which others may wish to listen to. Making custom events is made easy by having only the requirement of implementing `Event`. Selene makes it easy to make advanced events for several purposes, this can be done by extending one of the following types:
- `Cancellable`: Low level interface providing the required methods for a cancellable event. This allows you to make a cancellable event completely based on custom rules.
- `Targetable`: Low level interface providing the required methods for a event which targets any entity implementing `Target`. This allows you to make a event which affects (targets) a specific entity.
- `Filterable`: Low level interface providing the required methods for a event which can be affected by `@Filter`. Indicating the permitted `FilterTypes` which can be applied, and the accepted parameters. Parameters should be property names used internally by the event, and are only used to indicate whether or not a `@Filter` is applicable to the `Filterable`. The `isApplicable()` method takes the `@Filter` instance, which can be used to filter basic information early on using the information available inside the event itself.

Additionally three default implementations exist for some of these event types:
- `AbstractCancellableEvent`: Abstract type providing a basic `boolean` oriented cancellable implementation.
- `AbstractTargetEvent`: Abstract type providing a basic field based `Targetable` implementation. The value of `target` should not be `null`, but is allowed to be.
- `AbstractTargetCancellableEvent`: Abstract type combining the approaches of `AbstractCancellableEvent` and `AbstractTargetEvent` into one type.

### Quick posting
To make it easier to post events on the go, and directly compare the outcome, Selene makes it so you are not required to use the following code every time you wish to post a event:
```java
MyCustomEvent event = new MyCustomEvent();
Selene.getInstance(EventBus.class).post(event);
if (event.isCancelled()) { ... }
```
Instead, you can directly post the event, which returns itself after all synchronous listeners have finished:
```java
if (new MyCustomEvent().post().isCancelled()) { ... }
```