# Event Buses in Depth

<a id="source-event-buses-in-depth"></a> <a id="source-event-buses-in-depth-1"></a> <a id="source-bus-configurations"></a> <a id="source-single-handler"></a> <a id="source-many-handlers"></a> <a id="source-example-without-handler-ordering"></a> <a id="source-example-with-handler-ordering"></a>

An event bus (EBus for short) is a general-purpose mechanism for dispatching messages. EBuses bring a number of benefits:
+ **Abstraction** – Cut down on hard dependencies between systems.
+ **Event-driven programming** – Do away with polling so software scales and performs better.
+ **Cleaner application code** – Send messages safely without worrying about who handles them or whether anyone does.
+ **Concurrency** – Stage events from multiple threads so they run safely on another thread or in distributed applications.
+ **Predictability** – Offer control over how handlers on a bus are ordered.
+ **Debugging** – Capture messages for reporting, profiling, and introspection.

EBuses lend themselves to a wide variety of uses. Here are a few:
+ As a direct global function call
+ Dispatch processing to multiple handlers
+ Queue all calls, acting like a command buffer
+ As an addressable mailbox
+ For imperative delivery
+  For queued delivery
+  Automatic marshalling of a function call into a network message or other command buffer

You'll find the EBus source code inside the Lumberyard directory at `<root>\dev\Code\Framework\AZCore\AZCore\EBus\EBus.h`.

### Bus Configurations

EBuses can be set up for a range of usage patterns. The configurations covered here are the common ones, along with where each applies.

**Topics**
+ [Single Handler](bus-configurations.md)
+ [Many Handlers](bus-configurations.md)
+ [EBus with Addresses and a Single Handler](ebus-with-addresses-and-a-single-handler.md)
+ [EBus with Addresses and Many Handlers](ebus-with-addresses-and-a-single-handler.md)

### Single Handler

At its most basic, the bus is a many-to-one (or many-to-zero) channel, similar in spirit to a singleton.

One handler at most exists, and any sender can dispatch events to it. Senders skip the manual pointer checks and dereferencing. When no handler is attached to the bus, the event just gets dropped.

```
// One handler is supported.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Single;
 
// The EBus uses a single address.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
```

### Many Handlers

A second frequent setup permits many handlers at once. Reach for this when implementing observer patterns, subscriptions to system events, or broadcasting in general.

Handlers can be notified in either a defined or an undefined order; you pick which via the `HandlerPolicy` trait.

#### Example Without Handler Ordering

If you don't care about order, just set the `HandlerPolicy` trait to `Multiple`, like so:

```
// Multiple handlers. Events received in undefined order.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::Multiple;
 
// The EBus uses a single address.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
```

#### Example with Handler Ordering

When order does matter, set the `HandlerPolicy` trait to `MultipleAndOrdered` and supply your own handler-ordering function, as shown here:

```
// Multiple handlers. Events received in defined order.
static const AZ::EBusHandlerPolicy HandlerPolicy = AZ::EBusHandlerPolicy::MultipleAndOrdered;
 
// The EBus uses a single address.
static const AZ::EBusAddressPolicy AddressPolicy = AZ::EBusAddressPolicy::Single;
 
// Implement a custom handler-ordering function
struct BusHandlerOrderCompare : public AZStd::binary_function<MyBusInterface*, MyBusInterface*, bool>
{
    AZ_FORCE_INLINE bool operator()(const MyBusInterface* left, const MyBusInterface* right) const { return left->GetOrder() < right->GetOrder();  }
};
```
