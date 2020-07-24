In general, the surrogates would be executed in the following order:
- Parameters
- Methods
- Returns

Among a particular group, their order of execution by default is not guaranteed. As a rule of thumb, surrogates should be independent of each other and should not rely on the output of any other surrogate executed before them. However, in certain cases, order of execution is desired (such as bypassing the entire method and its surrogates if certain condition is not fulfilled). To ensure the surrogates in a group execute in an order, `IOrderOfExecution` must be used.

## Gotchas
- Attributes within a group with same `OrderOfExecution` can execute in any order.
- Some built in Surrogates provide an optional parameter to set their order of execution.
- The actual order of execution is an ascending order of `OrderOfExecution` variable of the respective attributes.