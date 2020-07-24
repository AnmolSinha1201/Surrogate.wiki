## Field Surrogates
Fields cannot be overridden in C#. The only way to reliably implement a field surrogate is to convert it into a property. Doing this in runtime means the two types (base and generated) are no longer compatible - one cannot inherit the other, as this would create an ambiguity between the field and property. Field surrogates however, can be achieved if we use compile time weaving, but this would create problems if reflection is being used somewhere in the code. To fix this, one would need to essentially build an entire analyzers. Therefore, it is unfeasible.

## Static classes and methods
C# does not allow static methods to be overridden. These static methods can be hidden using `new` keyword though. But this means, as soon as we back cast the generated type to the base type, we lose the ability to call the surrogate hook.

## Backing methods
Surrogate's engine puts in a backing method so that `base.ActualMethod(...)` can be called. These are necessary evil, as there is no way to call base method after overloading it using reflection. They however, follow a naming convention similar to backing fields of properties and can easily be distinguished if the developer is using reflection.

## Generics
This is for now a limitation, I am currently exploring ways to implement it in Surrogate in a clean way.

## Property Surrogates
This is for now a limitation, I am currently exploring ways to implement it in Surrogate in a clean way.