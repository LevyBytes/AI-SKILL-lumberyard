# Behavior Context: Events

<a id="source-events"></a>

Through an ID, events give you a way to broadcast or send an event straight to any object hooked onto the EBus.

By reflecting events to an EBus, you gain the ability to broadcast or send them from script, as the examples below show.

```
behaviorContext.EBus<TestBus>("TestBus")->
    Handler<TestBusHandler>()->
    Event("SetSum1", &TestBus::Events::SetSum1)->
    Event("GetSum1", &TestBus::Events::GetSum1);

```

Lua invocation:

```lua
local result = TestBus.Broadcast.GetSum1(1)
```

For information on addressing EBuses, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

For more information about the behavior context, see [Behavior Context in Depth](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-behavior-context-in-depth.md).


Prerequisites: [owning section or bus context](classes.md).
