Parameter surrogates allow you to do the following:
- Examine and modify single argument to a method.

A typical Parameter Surrogate would inherit from `IParameterSurrogate` interface and will implement
```cs
/// <summary>
/// <param name="Argument">The argument which was passed to the method.</param>
/// <returns>Return the new argument value.</returns>
/// </summary>
object InterceptParameter(object Argument);
```

Note that if the argument is `ref`, `out` or `params` and if it is modified, it will be reflected inside the actual method and eventually outside. The return values of these intercepts are forwarded to `IMethodSurrogate`.The actual parameter value passed to the method will be observed as a argument and it can be chained using similar surrogates. If it is chained, the parameter values returned by these surrogates would also be chained.

## Gotchas
- Also note that if the `AttributeUsage` of such attributes is anything but `Parameter`, they would simply be not called.
- A **method needs to be marked as `virtual` for this surrogate to actually work**. If the method is not `virtual`, it would simply be skipped.
- The order of execution of these surrogates is **not** guaranteed by default. Use `IOrderOfExecution` interface to ensure order.

## Changelog
- `v1.0.0` -> `v2.0.0` Changed the signature from `IParameterSurrogateInfo` class to simple arguments.