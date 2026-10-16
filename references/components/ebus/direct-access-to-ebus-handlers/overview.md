# Direct Access to EBus Handlers: Direct Access to EBus Handlers

<a id="source-direct-access-to-ebus-handlers"></a> <a id="source-direct-access-to-ebus-handlers-1"></a>

While the application runs, EBuses act as the communication spine between a component and the other noncomponent subsystems. Within a sizable application, EBus traffic can eat up a notable share of CPU and memory. On data-cache (D-Cache)–sensitive hardware like consoles, the volume of data lookups per EBus call can drag performance down. Cutting that lookup count is possible by holding a pointer to the EBus handler rather than calling through the EBus.

An EBus interaction yields the same result as a virtual function call on an EBus handler. That means you can take this route by grabbing a pointer straight to the handler at initialization, then later, at run time, calling the handler's function directly. Since you already know up front whether the handler pointer is null, there's no need to seed a request-bus return value on every call.

The code examples in this document compare the two approaches.
