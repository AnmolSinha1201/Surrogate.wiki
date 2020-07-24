Return surrogates allow you to do the following:
- Examine and modify the return values of a method.

A typical Return Surrogate would inherit from `IReturnSurrogate` interface and will implement
```cs
/// <summary>
/// <param name="Argument">The instance of object which called the method.</param>
/// <returns>Return true if execution has to proceed. Return false if execution has to be cancelled.</returns>
/// </summary>
object InterceptReturn(object Argument);
```
Note that this surrogate **DOES NOT** support `ref` return types. This is not feasible as `dotnet reflection` **DOES NOT** support returning refs. The actual return value passed by the method will be observed as an argument and it can be chained using similar surrogates. If it is chained, the return values returned by these surrogates would also be chained.

## Gotchas
- Also note that if the `AttributeUsage` of such attributes is anything but `ReturnValue`, they would simply be not called.
- A **method needs to be marked as `virtual` for this surrogate to actually work**. If the method is not `virtual`, it would simply be skipped.
- The order of execution of these surrogates is **not** guaranteed by default. Use `IOrderOfExecution` interface to ensure order.
- If used with reflection, the method will also return a `null` if the return type of the actual method is a `void`. This does not impact a standard usage of framework as while calling the actual method, we cannot observe the return values.

## Changelog
- `v1.0.0` -> `v2.0.0` Changed the signature from `IReturnSurrogate` class to simple arguments.