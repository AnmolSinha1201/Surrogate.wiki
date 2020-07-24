Method surrogates allow you to do the following:
- Examine and modify all the arguments to a method.
- Continue or cancel the execution of a method. In essence, one can bypass a method.

A typical Method Surrogate would inherit from `IMethodSurrogate` interface and will implement
```cs
/// <summary>
/// <param name="Item">The instance of object which called the method.</param>
/// <param name="Member">A MethodInfo which contains details of the method which was called.</param>
/// <param name="Arguments">A ref array, which contains the arguments to the method.</param>
/// <returns>Return true if execution has to proceed. Return false if execution has to be cancelled.</returns>
/// </summary>
bool InterceptMethod(object Item, MethodInfo Member, ref object[] Arguments);
```

Note that Arguments is a ref object array, and therefore when anything inside the array is modified, it will be reflected inside the actual method.
One can also use this to modify arguments if the actual method itself is a `ref`, `out` or `params`.

In case a `false` is returned from the implemented method, all the subsequent surrogates of type `IMethodSurrogate` would **NOT** be called. Furthermore, the actual method will also **NOT** be called. The execution of surrogates will then continue as normal, i.e. `IReturnSurrogate`s would be called normally. However, a `default(ReturnType)` would be the input parameter for them. In case the return type of actual method was `void`, a `null` would be passed to `IReturnSurrogate`.

## Gotchas
- Also note that if the `AttributeUsage` of such attributes is anything but `Methods`, they would simply be not called.
- A **method needs to be marked as `virtual` for this surrogate to actually work**. If the method is not `virtual`, it would simply be skipped.
- The order of execution of these surrogates is **not** guaranteed by default. Use `IOrderOfExecution` interface to ensure order.

## Changelog
- `v1.0.0` -> `v2.0.0` Removed the `Execute` sub method to allow for multiple `IMethodSurrogate` to be stacked. Actual methods are now executed outside `IMethodSurrogate`, and as a result, one can also no longer observe `ref` and `out` arguments coming out of an actual method call.
- `v1.0.0` -> `v2.0.0` Changed the signature from `IMethodSurrogateInfo` class to simple arguments.