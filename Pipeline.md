Pipelines provided an easy, type-safe and exception-safe means of breaking up large operations into smaller steps, known as pipes that can be executed in series. A collection of these pipes form a pipeline, where the result of the previous pipe becomes the input for the next pipe. 

The pipeline API consists of 2 built-in pipelines: `ConvertiblePipeline<P, I>` and `Pipeline<I>`, along with an `AbstractPipeline<P, I>` from which they both derive. There are also a number of built-in pipes, which allow you to customise what inputs you receive for a particular step. The pipelines are designed to be pipe independent, this means you can create and use custom pipes with the built-in pipelines without having to make your own pipeline class.

## The Pipes

Pipes provided the means to manipulate the data being processed by the pipeline. Pipes can be split into two different categories, depending on whether they extend `StandardPipe<I, O>` or `ComplexPipe<I, O>`. `Standard pipes primarily only provide alternative ways of presenting the data within the pipeline to that specific pipe. By default, the standard pipe takes in an `Exceptional<I>`, however, some of the built-in standard pipes receive this information in different ways. For example: 

```java
Pipe#Execute(I input, Throwable throwable) -> O

InputPipe#Execute(I input) -> O
```
