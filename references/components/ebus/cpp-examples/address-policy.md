# Usage and Examples: Address Policy, EBusAddressPolicy Options, EBusHandlerPolicy Options, Implementing a Handler

<a id="source-address-policy"></a> <a id="source-ebusaddresspolicy-options"></a> <a id="source-ebushandlerpolicy-options"></a> <a id="source-implementing-a-handler"></a>

The `AddressPolicy` trait sets how many addresses live on the EBus. The following example calls for just a single address, so no ID is needed.

```
// The EBus contains a single address.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
```

Real-world reasons to use a single-address policy cover any global EBus that isn't bound to a particular entity, application-specific ID, or object.

### EBusAddressPolicy Options

The `EBusAddressPolicy` offers these options:
+ **`Single`** – The EBus uses a single address. No ID is involved. It can run with a [single handler](../event-buses-in-depth/bus-configurations.md) or [many handlers](../event-buses-in-depth/bus-configurations.md).
+ **`ById`** – The EBus carries multiple addresses. When events are broadcast without an ID, the order addresses are notified in is left unspecified.
+ **`ByIdAndOrdered`** – The EBus carries multiple addresses. Here, though, broadcasting events without an ID lets us govern the order individual addresses are notified in. The `BusIdOrderCompare` definition opens that ordering up to arbitrary customization.

### EBusHandlerPolicy Options

The `EBusHandlerPolicy` offers these options:
+ **`Single`** – One handler per address is supported. Uses cover an EBus with a [single handler](../event-buses-in-depth/bus-configurations.md) or an [EBus with addresses and a single handler](../event-buses-in-depth/ebus-with-addresses-and-a-single-handler.md).
+ **`Multiple`** – Any number of handlers is allowed, and ordering is disregarded. Uses cover [many handlers](../event-buses-in-depth/bus-configurations.md) or an [EBus with addresses and many handlers](../event-buses-in-depth/ebus-with-addresses-and-a-single-handler.md).
+ **`MultipleAndOrdered`** – Any number of handlers is allowed, with handlers notified in a set order. The `BusHandlerOrderCompare` definition opens that ordering up to arbitrary customization.

### Implementing a Handler

A handler of an EBus inherits from `AZ::EBus<x>::Handler`. For convenience this was aliased as `ExampleInterfaceBus` in the [previous example](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-usage-and-examples.md#ebus-usage-and-examples-declaring), so the handler can derive from `ExampleInterfaceBus::Handler`.

```
#include "ExampleInterface.h"
 
// note: derives from bus handler, rather than directly from ExampleInterface
class MyHandler : protected ExampleInterfaceBus::Handler
{
public:
   void Activate();
 
protected:
   // Implement the handler interface:
   void DoSomething() override; // note:  Override specified.
   void SomeMessage() override;
   bool ReturnsValue(int x) override;
};
```

Note that a handler isn't connected to an EBus automatically, though it does disconnect on its own, since the `Handler` destructor calls `BusDisconnect`.

To actually attach to the EBus and begin receiving events, your handler has to call `BusConnect()`:

```
void MyHandler::Activate()
{
    // For a single EBus, this would be just BusConnect(). 
    // For multiple EBuses, you must specify the EBus to connect to:
    ExampleInterfaceBus::Handler::BusConnect();
}
```

`BusConnect()` is safe to call at any moment and from any thread.

When your EBus is addressed, attach to it by handing the EBus ID to `BusConnect()`.

```
// connect to the EBus at address 5.
ExampleAddressBus::Handler::BusConnect(5);
```


Prerequisites: [owning section or bus context](declaring-an-ebus.md).
