Property surrogates allow you to do the following:
- Examine and modify value of property's `getter` and `setter`

A typical Property Surrogate would inherit from `IMethodSurrogate` interface and will implement
```cs
/// <summary>
/// <param name="Argument">Actual value of a obtained through a property's getter.</param>
/// <returns>A modified value of returned to the caller.</returns>
/// </summary>
bool InterceptPropertyGet(object Argument);

/// <summary>
/// <param name="Argument">Actual value provided by the caller.</param>
/// <returns>Modified value passed to the actual setter.</returns>
/// </summary>
bool InterceptPropertySet(object Argument);
```

## Gotchas
- Also note that the `AttributeUsage` of such attributes must contain `Property`, or they would simply not be called.
- A **property needs to be marked as `virtual` for this surrogate to actually work**. If the property is not `virtual`, it would simply be skipped.
- The order of execution of these surrogates is **not** guaranteed by default. Use `IOrderOfExecution` interface to ensure order.

## Changelog
- Added in `2.1.0`