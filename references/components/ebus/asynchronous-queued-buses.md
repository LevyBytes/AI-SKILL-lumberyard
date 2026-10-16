# Asynchronous/Queued Buses: Asynchronous/Queued Buses

<a id="source-asynchronousqueued-buses"></a>

To set up an EBus whose events can be queued and dispatched asynchronously, add this to the EBus declaration:

```
static const bool EnableEventQueue = true;
```

`QueueBroadcast` and `QueueEvent` let you stage events on an EBus so you can flush them afterward from a thread or location you control.

When you reach the right location or thread to flush the queue, call the following:

```
ExampleInterfaceBus::ExecuteQueuedEvents();
```
