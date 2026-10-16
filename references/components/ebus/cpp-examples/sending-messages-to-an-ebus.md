# Usage and Examples: Sending Messages to an EBus

<a id="source-sending-messages-to-an-ebus"></a>

Anybody who can include the header is free to message the EBus at any moment. Building on the earlier example, a totally unrelated class can fire a `DoSomething` call on the EBus:

```
#include "ExampleInterface.h" // Note: You don't need to include MyHandler.h.
...
ExampleInterfaceBus::Broadcast(&ExampleInterfaceBus::Events::DoSomething);
```

EBuses also accept a macro-based syntax. That syntax is on its way out, but you'll still run into it in Lumberyard source code. For the earlier example, the macro form is as follows.

```
#include "ExampleInterface.h"
// Note:  You don't need to include MyHandler.h.
...
EBUS_EVENT(ExampleInterfaceBus, DoSomething);
```

When your EBus is addressed, you can aim events at a specific address ID. Events broadcast globally reach every address.

```
// Broadcasts to ALL HANDLERS on this EBus regardless of address (even if the EBus has addresses)
ExampleAddressBus::Broadcast(&ExampleAddressBus::Events::Test);
  
// Broadcasts only to handlers connected to address 5.
ExampleAddressBus::Event(5, &ExampleAddressBus::Events::Test);
```


Prerequisites: [owning section or bus context](declaring-an-ebus.md).
