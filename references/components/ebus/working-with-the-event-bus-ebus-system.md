# Working with the Event Bus \(EBus\) system

<a id="source-working-with-the-event-bus-ebus-system"></a> <a id="source-working-with-the-event-bus-ebus-system-1"></a> <a id="source-how-components-use-ebuses"></a> <a id="source-notification-buses"></a> <a id="source-setting-up-a-notification-bus"></a> <a id="source-setting-up-a-handler"></a> <a id="source-request-buses"></a> <a id="source-setting-up-a-request-bus"></a>

Event buses (EBuses) are the general-purpose communication system Lumberyard relies on to send notifications and take in requests. They're configurable and accommodate a broad set of use cases.

To talk to the engine or to other components in Lumberyard, pull in the relevant component's or system's EBus or API header in your code, then issue calls against the EBuses it exposes. This lets you swap engine-level system APIs for ones you implement in a gem. You could, for instance, replace Lumberyard's audio system with your own EBus handler, giving you full control over audio with no need to recompile the engine.

For examples of EBus usage, see [Usage and Examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-usage-and-examples.md).

For in-depth information about EBuses, including conceptual diagrams, see [Event Buses in Depth](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-in-depth.md).

For C++ API reference documentation on the core EBus code, see the [EBus API Reference] in the [Amazon Lumberyard C++ API Reference].

### How Components Use EBuses

There are two usual ways components rely on EBuses: dispatching events or handling requests. The bus that dispatches events is a `notification` bus, and the bus that takes requests is a `request` bus. A component might supply one kind, both kinds, or none at all. The EBus class serves both bus types, but you set each up differently. The sections below walk through configuring notification buses, event handlers, and request buses.

### **Notification Buses**

Events go out over notification buses. Handlers, each implementing a function to deal with the event, receive them. A handler connects to the bus first; from then on, each event the bus dispatches triggers the handler's function. This section covers wiring up a notification bus that dispatches an event together with a handler that receives it.

### Setting up a Notification Bus

**To set up a bus to dispatch events**

1. Define a class that inherits from . This class will be the interface for the [EBus].

1. Override individual `EBusTraits` properties to shape how your bus behaves. The three `EBusTraits` notification buses most often override are `AddressPolicy`, which sets how many addresses the EBus holds; `HandlerPolicy`, which sets how many handlers may attach to each address; and `BusIdType`, the ID type used to address the EBus when addresses are in play. As an example, notification buses frequently want several addresses keyed by entity ID, so they replace the default `AddressPolicy` with  and set `BusIdType` to .

1. Declare a function for each event that the EBus will dispatch. Handler classes will implement these functions to handle the events.

1. Declare an EBus that takes your class as a template parameter.

1. Send events. Which function you pick to send the event hinges on the addresses you're targeting, whether a value comes back, the order handlers are called in, and whether the event is queued.
   + To reach every handler connected to the EBus, use . When an EBus carries multiple addresses,  lets you target only the handlers attached at a given ID. In performance-critical code you can skip the address lookup with the `Event()` variants that take a pointer rather than an ID.
   + When an event hands back a value, use  or  to capture the result.
   + To have handlers receive events in reverse, use  or .
   + To fire events asynchronously, queue them. A queued event waits to run until the queue is flushed. Turn on queuing by setting the  trait. Queue events with `QueueBroadcast()` or `QueueEvent()`, and flush the queue with `ExecuteQueuedEvents()`.

### Setting up a Handler

**To enable a handler class to handle the events dispatched by a notification bus**

1. Derive your handler class from `<BusName>::Handler`. As an example, a class meant to handle tick requests should derive from .

1. Implement the EBus interface so the handler class knows how to deal with the events. With the tick bus, for instance, a handler class would implement `OnTick()`.

1. Connect to and disconnect from the bus at the right spots inside your handler class's code. Call `<BusName>:Handler::BusConnect()` to attach and `<BusName>:Handler::BusDisconnect()` to detach. When the handler class is a component, connect inside `Activate()` and disconnect inside `Deactivate()`. Non-components usually connect in the constructor and disconnect in the destructor.

### **Request Buses**

A request bus takes in and services requests. As a rule, just one class handles the requests for a given request bus.

### Setting up a Request Bus

The first several steps for a request bus mirror those for a notification bus. Beyond that, you also have to write the handlers that service the requests.

**To set up a request bus**

1. Define a class that inherits from `EBusTraits`. This class will be the interface for requests made to the EBus.

1. Override individual `EBusTraits` properties to shape how your bus behaves. The two `EBusTraits` request buses most often override are `AddressPolicy`, which sets how many addresses the EBus holds, and `HandlerPolicy`, which sets how many handlers may attach to each address. Since a request bus usually has just one handler class, for example, request buses commonly swap the default handler policy for .

1. Declare a function for each event the handler class will field requests about. Other classes call these functions to make requests of the handler class.

1. Declare an EBus that takes your class as a template parameter.

1. Implement a handler for the events as described in the previous section [Setting up a Handler](working-with-the-event-bus-ebus-system.md).
