# Retrieving Return Values: Retrieving Return Values

<a id="source-retrieving-return-values"></a>

When you make a synchronous call, you can also hand in a variable to hold the result:

```
// ALWAYS INITIALIZE YOUR RESULT!!!
// Since there may be nobody connected to the EBus, your result may not be populated.
bool result = false;
ExampleInterfaceBus::BroadcastResult(result, &ExampleInterfaceBus::Events::ReturnsValue, 2);
```

In this case, the `result` variable stays untouched when no handlers are connected to the EBus. When one or more handlers are connected, `operator=()` runs against `result` for each handler.
