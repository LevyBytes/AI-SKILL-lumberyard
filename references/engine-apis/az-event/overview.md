# AZ::Event: AZ::Event, AZ::Event<...>

<a id="source-azevent"></a> <a id="source-azevent-1"></a>

You turn to the `AZ::Event` template class for publishing and subscribing to single-value messages among your game's various components. Its job is to supplant the value-based event pub/sub patterns that today lean on EBus, only with far simpler syntax. The wins from this newer system are several: leaner code, a smaller file count, the disappearance of bulky aggregate interfaces in cases where a handler wants only some of the events, and snappier dispatch of value changes out to the handlers that subscribed.

Defined as the C++ template `template <typename... Params>`, `AZ::Event` lives in this header: `%INSTALL-ROOT%\dev\Code\Framework\AzCore\AzCore\Ebus\Event.h`

**Important**
As of Amazon Lumberyard version 1.24, `AZ::Event `limitations include the following:
The event system runs single-threaded only. Handlers should call `Connect()` and `Disconnect()` from the very thread dispatching the events.
A handler can bind only to an event instance that already exists. Binding ahead of an event's creation isn't possible (the way it is with an address-by-ID EBus).
Any one handler can bind to only a single event. Wiring one handler to several events isn't allowed.
Handlers produce no return results. The handler function signature is required to return void.
There's no event queuing. You could build a queue as a modular handler wrapper, but under the single-threaded implementation every event dispatches to all handlers immediately.

Along with a `Handler` class, `AZ::Event` supplies these explicit constructors:
+ `Handler(std::nullptr_t)`
+  `Handler(Callback callback)`
+ `Handler(const Handler& rhs)`
+ `Handler(Handler&& rhs)`

`AZ::Event::Handler` has the following methods defined on it:
+ To connect to a `Handler` instance: `void Connect(Event<Params...>& event);`
+ To disconnect from a `Handler` instance: `void Disconnect();`

**Example usage**
+ To create an event for handling, declare an instance of `AZ::Event` with the following C++ syntax:

`AZ::Event<{type}> {name_of_event};`

For example, to declare an event that can publish a Boolean value:

`AZ::Event<bool> isPlayerActive;`
+ To declare a handler that will process the event when it is signaled:

`AZ::Event<bool>::Handler playerActiveHandler([]({type} value) {});`

For example, to create a handler for the event from the previous example:

`AZ::Event<bool>::Handler playerActiveHandler([](bool value) {});`

Once both the event and its handler are declared in your header, connecting to and signaling that event is open to you. The simple example here builds on the declarations and calls shown just above:

```
// Declaration in your header
AZ::Event<bool> isPlayerActive; // Declare the event
AZ::Event<bool>::Handler playerActiveHandler([](bool value) {}); // Declare our handler
 
// Usage in your code
handler.Connect(isPlayerActive); // Connect the handler to to our event
// ...
isPlayerActive.Signal(true); // Signal the event to inform subscribers that the player is active
```

A meatier example follows: it fires several events and leans on a class for handling them:
