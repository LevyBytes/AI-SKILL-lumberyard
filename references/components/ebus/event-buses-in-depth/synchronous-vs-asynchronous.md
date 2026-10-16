# Event Buses in Depth: Synchronous vs. Asynchronous, Additional Features

<a id="source-synchronous-vs-asynchronous"></a> <a id="source-additional-features"></a>

Messaging on an EBus can be synchronous or asynchronous (queued).

**Synchronous Messaging**
A synchronous message goes out to every handler the moment an EBus event is raised. Going synchronous narrows your options for asynchronous programming, but it brings these upsides:
+ No closure has to be stored. Arguments pass straight through to callers.
+ You can grab a result back from a handler right away (the event's return value).
+ There's no latency involved.

**Asynchronous Messaging**
Going asynchronous brings these upsides:
+ It opens up far more room for parallelism and is better positioned for the future.
+ It lets you queue messages from any thread and dispatch them on a thread you trust (the main thread, or whichever one you pick).
+ The code you write for it naturally absorbs latency and ports easily to actor models and other distributed systems.
+ How fast the event-raising code runs no longer hinges on how efficient the event-handling code is.
+ Within performance-critical code, asynchronous messages can boost i-cache and d-cache performance, since they call through fewer virtual functions.

For information on declaring an EBus for queing and sending messages asynchronously, see [Asynchronous/Queued Buses](../asynchronous-queued-buses.md).

### Additional Features

EBuses ship with further capabilities that cover assorted patterns and use cases:
+ **Cache a pointer to which messages can be dispatched** – Useful for EBuses that carry IDs. Rather than resolving the EBus address by ID on every event, you can dispatch faster through the cached pointer.
+ **Queue any callable function on an EBus** – With queued messaging, you can stage a Lambda or bound function against an EBus to run on a different thread. This works well for thread-safe queuing in general.

Prerequisites: [owning section or bus context](bus-configurations.md).
