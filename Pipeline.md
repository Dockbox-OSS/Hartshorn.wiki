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

As an example, let's see how you would create a `ListenerPipe` that takes in an input but doesn't return anything, with the input being automatically returned by the pipe interface:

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
