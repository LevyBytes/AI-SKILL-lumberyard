# Return Values from Multiple Handlers: Return Values from Multiple Handlers

<a id="source-return-values-from-multiple-handlers"></a>

There are situations where you have to combine the return value of a function across multiple handlers. Imagine you want to poll every handler about whether any of them objects to shutting an application down, and a single true should halt the shutdown. This approach wouldn't be enough:

```
// Counterexample: returnValue contains only the result of the final handler.
bool returnValue = false;
SomeInterfaceBus::BroadcastResult(returnValue, &SomeInterfaceBus::Events::DoesAnyoneObject);
```

Since the EBus runs `operator=` per handler, `returnValue` ends up holding only the last handler's result.

The fix is to build a class that gathers your results by overriding `operator=`. Several built-in types do this, and you can roll your own:

```
#include <AZCore/EBus/Results.h>
 
...
AZ::EBusAggregateResults<bool> results;
SomeInterfaceBus::BroadcastResult(results, &SomeInterfaceBus::Events::DoesAnyoneObject);
 
// results now contains a vector of all results from all handlers.
 
// alternative:
AZ::EBusLogicalResult<bool, AZStd::logical_or<bool>> response(false);
SomeInterfaceBus::BroadcastResult(response, &SomeInterfaceBus::Events::DoesAnyoneObject);
 
// response now contains each result, using a logical OR operation. So all responses are OR'd with each other.
```

**Note**
More building blocks (arithmetic results, for example) live inside the `results.h` file.
