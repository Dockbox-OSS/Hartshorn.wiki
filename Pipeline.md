Pipelines provided an easy, type-safe and exception-safe means of breaking up large operations into smaller steps, known as pipes that can be executed in series. A collection of these pipes form a pipeline, where the result of the previous pipe becomes the input for the next pipe. 

The pipeline API consists of 2 built-in pipelines: `ConvertiblePipeline<P, I>` and `Pipeline<I>`, along with an `AbstractPipeline<P, I>` from which they both derive. There are also a number of built-in pipes, which allow you to customise what inputs you receive for a particular step. The pipelines are designed to be pipe independent, this means you can create and use custom pipes with the built-in pipelines without having to make your own pipeline class.

## The Pipes

Pipes provided the means to manipulate the data being processed by the pipeline. Pipes can be split into two different categories, depending on whether they extend `StandardPipe<I, O>` or `ComplexPipe<I, O>`. `Standard pipes primarily only provide alternative ways of presenting the data within the pipeline to that specific pipe. By default, the standard pipe takes in an `Exceptional<I>`, however, some of the built-in standard pipes receive this information in different ways. For example: 

```c#
Pipe#execute(I input, Throwable throwable) -> O

InputPipe#execute(I input) -> O
```

Complex pipes, on the other hand, can take advantage of public methods within the pipeline class to enable the formation of complex pipeline behaviour. Currently, the only built-in complex pipe is `CancellablePipe<I, O>`.

### Custom Pipes

You can very easily create custom pipes by either extending `StandardPipe<I, O>` or `ComplexPipe<I, O>` and implementing their respective `Apply` methods, which should be used to call an abstract method with the parameters you desire. The apply method that you override is responsible for converting the input (A simple `Exceptional<I>` for standard pipes) into the input parameters you wish. You can also override their default implementations of `getType` if you need to know the specific class of the pipe, even when creating pipes through lambda expressions. It's also important to add a static of method to each pipe you with to use lambda expressions with as the pipeline cannot differentiate between the different pipes.

As an example, let's see how you would create a `ListenerPipe` that takes in an input but doesn't return anything, with the input being automatically returned by the pipe interface. The first thing to consider is which type of pipe should be extended? As this is at its core, once again another way of displaying the information of the pipeline to the user it should extend `StandardPipe<I, O>`.

```java
@FunctionalInterface
public interface ListenerPipe<I> extends StandardPipe<I, I> {

    void execute(I input) throws Exception;

    @Override
    default I apply(Exceptional<I> input) throws Exception {
        this.execute(input.orNull());
        return input.orNull();
    }

    // A static method that allows you to create instances of this
    // pipe through lambda expressions for the pipeline.
    static <I> ListenerPipe<I> of(ListenerPipe<I> pipe) {
        return pipe;
    }
}
```

Another important thing to note here is how all the method signatures have `throws Exception`. This means you can avoid having to catch any exceptions thrown in your pipe as this is handled by the pipeline. Any exception thrown by a pipe will be caught and passed to the next pipe in the pipeline.

## Pipeline Usage

The first built-in pipeline is simply `Pipeline<I>`. It cannot have its type changed, so each pipe in the pipeline takes in the same type it outputs. So where might you find a `Pipeline<I>` useful? One such application is an Event Bus. Without going into too much depth into the finer details of designing an event bus, let's consider the following simple listener class, which contains 2 methods that listen to `ChatEvents` from the event bus:

```java
public class EventListeners {

    @Listener
    public void helloEventListener(Event event) {
        if (!(event instanceof ChatEvent)) return;

        ChatEvent chatEvent = (ChatEvent)event;
        if (chatEvent.getMessage().contains("Hello")) {
            // Say hi back.
            System.out.println("Hey there!");
        }
    }

    @Listener
    public void pipelinesAreCoolListener(Event event) {
        if (!(event instanceof ChatEvent)) return;

        ChatEvent chatEvent = (ChatEvent)event;
        chatEvent.setMessage(
            chatEvent.getMessage()
                // Spice up the message.
                .replace("pipelines are cool", "~~~ Pipelines Are Cool ~~~")
        );
    }
}
```

This class has 2 event listeners, one which responds to "Hello" and the other that modifies the event's message if it contains "pipelines are cool". This can be very easily registered to the event bus by utilising the `ListenerPipe` we defined previously.

```java
private Pipeline<Event> eventBus = new Pipeline<>();

public void registerListeners(Object listener) {
    Collection<Method> methods = SeleneUtils.getAnnotedMethods(listener.getClass(), Listener.class, l -> true);

    for (Method method : methods) {
        this.eventBus.addPipe(ListenerPipe.of(input -> method.invoke(listener, input)));
    }
}

//...
this.registerListeners(new EventListeners());
```

### Processing Data

Pipelines provide several different ways of processing data for both collections and individual pieces of data as summarised in the table below:

Method          | Input         | Returns              | Note                    
----------------|---------------|----------------------|-------------------
process         |`I`            |`Exceptional<I>`      | The output wrapped in an exceptional.
processUnsafe   |`I`            |`I`                   | The output returned may be null.
processAll      |`Collection<I>`|`List<Exceptional<I>>`| Each output wrapped in an exceptional.
processAllSafe  |`Collection<I>`|`List<I>`             | Null outputs are excluded from the returned list.
processAllUnsafe|`Collection<I>`|`List<I>`             | All the outputs are returned and may be null.

In the context of the event bus, this means we can either process events individually, or as a collection like so:

```java
Event helloMessage = new ChatEvent("Hello Pumbas!");
Event pipelinesAreCoolMessage = new ChatEvent("Don't you think pipelines are cool?");

Exceptional<Event> output = this.eventBus.process(helloMessage);
List<Exceptional<Event>> outputs = this.eventBus.processAll(Arrays.asList(helloMessage, pipelinesAreCoolMessage)); 
```

### Passing Forwards

Let's consider what happens if a pipe throws an exception. In this situation, the thrown exception is captured and passed to the next pipe, however, this means that no output is returned. In this situation, the pipeline attempts to _pass forward_ the previous input. This is particularly significant in the case of the event bus where you don't want the pipeline to be reliant on the implementation of the listeners. By _passing forward_ the previous input, the event can be continued to be passed on to subsequent pipes, enabling the continuation of the event bus. 

### Cancellable Pipes