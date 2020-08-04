Surrogate allows you to build your own types in runtime. This is done through the Dynamic Type Builder API. One can get started with

```cs
public static TypeBuilder ToTypeBuilder(this Type BaseType, string TypeName)
```
If BaseType is `null`, the generated type does not inherit from an existing one. Developers can also add custom attributes to this. Refer to the custom attributes section for this purpose.

Additional fields and properties might be added using
```cs
public static FieldBuilder AddField(this TypeBuilder Builder, string MemberName, Type MemberType, FieldAttributes Attributes = FieldAttributes.Public)
public static FieldBuilder AddField(this TypeBuilder Builder, FieldInfo Field)
public static PropertyBuilder AddProperty(this TypeBuilder Builder, PropertyInfo Property)
public static PropertyBuilder AddProperty(this TypeBuilder Builder, string MemberName, Type MemberType, MethodAttributes MAttributes = DefaultPropertyAttributes)
```
Note that `FieldBuilder` and `PropertyBuilder` is being returned from these methods, and therefore we can use these returned builders to add attributes. Refer to attributes section for this purpose.

One can also implement an interface using the following extension method on the `TypeBuilder`.
```cs
public static List<PropertyBuilder> ImplementInterface(this TypeBuilder typeBuilder, Type Interface)
```
This is limited implementation, currently used only to add properties of an interface. Methods aren't implemented by default. This is subject to change in future. Also note that this method returns `List<PropertyBuilder>`. This means, we can add attributes to the implemented properties.

Once the type is built, developers can call `CreateType()` to get a type.

More documentation coming soon.