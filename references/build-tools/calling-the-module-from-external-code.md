# Calling the Module from External Code: Calling the Module from External Code

<a id="source-calling-the-module-from-external-code"></a>

Reaching into your module is a matter of calling your public function over EBus. The `SayHello` function is what this example runs with.

```
#include <HelloWorld/HelloWorldBus.h>
 
void InSomeFunctionSomewhere()
{
    // ...
	// Invoke the call through EBus.
    EBUS_EVENT(HelloWorld::HelloWorldRequestBus, SayHello, "Bruce");
    // ...
}
```
