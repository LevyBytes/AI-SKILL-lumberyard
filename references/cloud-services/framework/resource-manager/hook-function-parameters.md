# Hook Function Parameters: Hook Function Parameters

<a id="source-hook-function-parameters"></a>

Every hook function receives the following when called:
+ One parameter standing in for the hook function
+ A few keyword arguments unique to each hook function

That first parameter standing in for the hook function is a [`HookModule` object](hook-module-object.md). The key property the `HookModule` object exposes is `context`, a [Context Object](context-object.md). Through the `Context` object, your hook function reaches the project's Cloud Canvas Resource Manager configuration data.
