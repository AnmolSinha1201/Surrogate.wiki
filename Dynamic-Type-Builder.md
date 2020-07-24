Surrogate allows you to build your own types in runtime. This is done through the Dynamic Type Builder API. One can get started with

```cs
public static TypeBuilder ToTypeBuilder(this Type BaseType, string TypeName)
public static void AddAttributes(this TypeBuilder Builder, List<CustomAttributeData> CustomAttributes)
```
If BaseType is `null`, the generated type does not inherit from an existing one. Developers can also add custom attributes to this.

Additional fields and properties might be added using
```cs
public static FieldBuilder AddField(this TypeBuilder Builder, string MemberName, Type MemberType, FieldAttributes Attributes = FieldAttributes.Public)
public static FieldBuilder AddField(this TypeBuilder Builder, MemberInfo Member, FieldAttributes Attributes = FieldAttributes.Public)
public static PropertyBuilder AddProperty(this TypeBuilder Builder, MemberInfo Member, MethodAttributes MAttributes = MethodAttributes.Public | MethodAttributes.HideBySig | MethodAttributes.SpecialName)
public static PropertyBuilder AddProperty(this TypeBuilder Builder, string MemberName, Type MemberType, MethodAttributes MAttributes = DefaultPropertyAttributes)
```
and attributes can be added to them using their own `AddAttribute` methods.

Once the type is built, developers can call `CreateType()` to get a type.

More documentation coming soon