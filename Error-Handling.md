Since one cannot pass `Action<string>` to an attribute, there needs to be a way to control the action taken when there is an error or certain condition is not satisfied. This can be simply throwing an exception to logging into Console. The unified way to control this in `Surrogate` is through `IErrorAction` interface, in which one has to implement
```cs
Action<string> ErrorAction { get; set; }
```

Gnerally speaking, this is implemented as
```cs
private static Action<string> DefaultErrorAction = ErrorText => throw new Exception(ErrorText);
public Action<string> ErrorAction 
{ 
	get { return DefaultErrorAction; }
	set { DefaultErrorAction = value; }
}
```

Developers can now set the `DefaultErrorAction` or `ErrorAction` to change behavior of a surrogate throughout the project.