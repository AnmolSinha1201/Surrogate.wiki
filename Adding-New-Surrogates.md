Adding a new Surrogate is as easy as it can get. One has to declare an attribute which inherits `IMethodSurrogate` or `IParameterSurrogate` or `IReturnSurrogate` or any combination of them. A typical code usually looks like the following

```cs
[AttributeUsage(AttributeTargets.Parameter | AttributeTargets.ReturnValue)]
public class Between : Attribute, IParameterSurrogate, IReturnSurrogate, IErrorAction, IOrderOfExecution
{
	public double LowerBound, UpperBound;
	public Between(double LowerBound, double UpperBound)
	{
		this.LowerBound = LowerBound;
		this.UpperBound = UpperBound;
	}

	public object InterceptParameter(object Argument)
	{
		var arg = Convert.ToDouble(Argument);

		if (arg > UpperBound || arg < LowerBound)
			ErrorAction($"{nameof(Between)} : Argument out of bounds");

		return Argument;
	}

	public object InterceptReturn(dynamic Argument)
	{
		var arg = Convert.ToDouble(Argument);

		if (arg > UpperBound || arg < LowerBound)
			ErrorAction($"{nameof(Between)} : Return value out of bounds");

		return Argument;
	}
}
```

However, if one is interested in ensuring that their Surrogate follow a particular order of execution, they should use `IOrderOfExecution`. The variable `OrderOfExecution` is usually set through the constructor while setting the attribute. The code usually looks like:
```cs
private int DefaultOrderOfExecution = 0;
public int OrderOfExecution 
{
	get { return DefaultOrderOfExecution; }
	set { DefaultOrderOfExecution = value; }
}
```

To control how the error is handled, one usually uses `IErrorAction`, and uses a static field to back the property `ErrorAction` so that one can control it's behavior across all the instances. It typically looks like
```cs
private static Action<string> DefaultErrorAction = ErrorText => throw new Exception(ErrorText);
public Action<string> ErrorAction 
{ 
	get { return DefaultErrorAction; }
	set { DefaultErrorAction = value; }
}
```

One is of course free to pick which features they desire and which they don't. The generated types are Cached, so using a Surrogate multiple times has no effect other than the cost of calling the correct function.