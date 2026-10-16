# Event Buses in Depth

<a id="source-ebus-with-addresses-and-a-single-handler"></a> <a id="source-example-without-address-ordering"></a> <a id="source-example-with-address-ordering"></a> <a id="source-ebus-with-addresses-and-many-handlers"></a> <a id="source-example-without-address-ordering-1"></a> <a id="source-example-with-address-ordering-1"></a>

EBuses can also be addressed by a custom ID. An event sent to a particular ID reaches the handlers bound to that ID, while an event broadcast with no ID reaches handlers at every address.

A typical scenario is messaging among the components of one entity, or between components of separate but related entities. There the entity ID serves as the address.

#### Example Without Address Ordering

In the example below, messages broadcast with an ID land at each address in no set order.

```
// One handler per address is supported.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;
 
// The EBus has multiple addresses. Addresses are not ordered.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::ById;
 
// Messages are addressed by EntityId.
using BusIdType = AZ::EntityId;
```

#### Example With Address Ordering

In the example below, messages broadcast with an ID land at each address in a defined order.

```
// One handler per address is supported.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;
 
// The EBus has multiple addresses. Addresses are ordered.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::ByIdAndOrdered;
 
// Messages are addressed by EntityId.
using BusIdType = AZ::EntityId;
 
// Addresses are ordered by EntityId.
using BusIdOrderCompare = AZStd::greater<BusIdType>;
```

### EBus with Addresses and Many Handlers

The previous setup caps each address at one handler. That's frequently what you want, to lock down ownership of an EBus for a given ID as in the singleton case above. But when you'd rather allow more than one handler per address, you can set the EBus up that way:

#### Example: Without Address Ordering

In the example below, messages broadcast with an ID land at each address in no set order. At each address, the sequence in which handlers get the message follows `EBusHandlerPolicy`, which here is just `ById`:

```
// Allow any number of handlers per address.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Multiple;
 
// The EBus has multiple addresses. Addresses are not ordered.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::ById;
 
// Messages are addressed by EntityId.
using BusIdType = AZ::EntityId;
```

#### Example: With Address Ordering

In the example below, messages broadcast with an ID land at each address in a defined order. At each address, the sequence in which handlers get the message follows the `EBusHandlerPolicy`, which here is `ByIdAndOrdered`.

```
// Allow any number of handlers per address.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Multiple;
 
// The EBus has multiple addresses. Addresses are ordered.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::ByIdAndOrdered;
 
// We address the bus EntityId.
using BusIdType = AZ::EntityId;
 
// Addresses are ordered by EntityId.
using BusIdOrderCompare = AZStd::greater<BusIdType>;
```


Prerequisites: [owning section or bus context](bus-configurations.md).
