# Common Tasks, EBuses, and Handlers: Use an EBus from Another Component, Use Tick Events

<a id="source-use-an-ebus-from-another-component"></a> <a id="source-use-tick-events"></a>

****

| --- |--- |
| Bus | AZ::EntityBus |
| Events | OnEntityActivated, OnEntityDeactivated |
| File | EntityBus.h |

Both the `OnEntityActivated` and `OnEntityDeactivated` events fire once every component on an entity has run its `Activate()` or `Deactivate()` function. They come in handy when your component wants to use an EBus that a sibling component already configured inside its `Activate()` function.

### Use Tick Events

****

| --- |--- |
| Bus | AZ::TickBus |
| Event | OnTick |
| File | TickBus.h |

A tick is a slice of time produced by the component application. The `OnTick` event announces that the application has emitted a tick, and it fires once per frame. Out of the box, handlers receive events in the order the components were initialized, though you can change that. For more information, see [Tick Bus and Components](../../tick-bus-and-components/overview.md).


Prerequisites: [owning Common Tasks, EBuses, and Handlers context](detect-mouse-keyboard-or-other-button-events.md).
