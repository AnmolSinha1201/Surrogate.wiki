`DynamicTypeBuilder` allows one to add any attribute (even if it is not a Surrogate) to a `Field`, `Property`, `Type`, `Method` and so on. This can be done in following ways

## Using `CustomAttributeBuilder`
Developers can define their own `CustomAttributeBuilder` object, and pass it to `SetCustomAttribute` method which is available in dotnet core. This is the default way ANY attribute in dotnet core is assigned on runtime. This is also the most preferred way to create a new attribute from scratch and assign it to a member of a type. In case a similar attribute does not already exists, this is the most performant way to create the `CustomAttributeBuilder`.

## Using `CustomAttributeData`
In certain cases, developers have already created and applied an attribute to a member of an existing class. Therefore, instead of creating a new attribute from scratch (using `CustomAttributeBuilder`), developers can get those attributes using the method `.GetCustomAttributeData()` or it's various variations present in dotnet core by default. They can then do either of the following:
- Use the extension method `.ToCustomAttributeBuilder()` on the `CustomAttributeData` to convert it to `CustomAttributeBuilder` and use `SetCustomAttribute` (same as previous option)
- Use `.AddAttribute()` extension method on `FieldBuilder` or `PropertyBuilder` or `TypeBuilder` to add those attributes.

## Using `CreateCustomAttributeBuilder<T>`
As an alternative to create `CustomAttributeBuilder` from scratch, one can also use `CreateCustomAttributeBuilder<T>` to create the `CustomAttributeBuilder`. So, attributes like
```cs
[Foobar(123)]
```
becomes
```cs
CreateCustomAttributeBuilder<Foobar>(123)
```
The limitation of this method is that it cannot do implicit type conversion. So, if the required argument is a `double`, but if we are passing an `int`, this method will throw an exception.

## Using `CreateCustomAttributeBuilder` with expressions
The limitation of earlier overload of `CreateCustomAttributeBuilder` can be overcome by using it with expression. So, attributes like
```cs
[Foobar(123)]
```
becomes
```cs
CreateCustomAttributeBuilder(() => new Foobar(123))
```
This is the most flexible way to create the attribute, but it's also the slowest.

## General guideline
One should ALWAYS try to cache attributes created using any of the above method as reusing a cached `CustomAttributeBuilder` is a lot faster than creating a new one from scratch. For most intents and purposes, reflection is fast enough to be used in general scenario, where every single millisecond is not important. Surrogate internally caches all the types provided to it for performance purposes.