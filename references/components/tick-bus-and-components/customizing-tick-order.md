# Tick Bus and Components

<a id="source-customizing-tick-order"></a> <a id="source-event-based-programming-and-event-based-polling-best-practices"></a> <a id="source-event-based-polling"></a> <a id="source-event-based-programming"></a> <a id="source-use-notifications-to-make-your-components-easy-to-use"></a>

Out of the box, a handler is served events in the order its components were initialized. To steer the order in which your component receives `OnTick` events, override `GetTickOrder()` so it returns a custom integer. That integer fixes where your component ticks relative to the others on the tick bus. Smaller values tick ahead of larger ones. Any value goes. As a convenience, the `AZ::ComponentTickBus` enum (`TickBus.h`) ships some preset values. They appear in the table below.

**Tick Order Preset Values**

| Name (C++) | Name (Lua/Script Canvas) | Value | Description |
| --- | --- | --- | --- |
| `TICK_FIRST` | TickOrder.First | 0 | First position in the tick handler order. |
| `TICK_PLACEMENT` | TickOrder.Placement | 50 | Suggested tick handler position for components that need to be early in the tick order. |
| `TICK_INPUT` | TickOrder.Input | 75 | Suggested tick handler position for input components. |
| `TICK_GAME` | TickOrder.Game | 80 | Suggested tick handler position for game-related components. |
| `TICK_ANIMATION` | TickOrder.Animation | 100 | Suggested tick handler position for animation components. |
| `TICK_PHYSICS` | TickOrder.Physics | 200 | Suggested tick handler position for physics components. |
| `TICK_ATTACHMENT` | TickOrder.Attachment | 500 | Suggested tick handler position for attachment components. |
| `TICK_PRE_RENDER` | TickOrder.PreRender | 750 | Suggested tick handler position to update render-related data. |
| `TICK_DEFAULT` | TickOrder.Default | 1000 | Default tick handler position when the handler is constructed. |
| `TICK_UI` | TickOrder.UI | 2000 | Suggested tick handler position for UI components. |
| `TICK_LAST` | TickOrder.Last | 100000 | Last position in the tick handler order. |

How to override the `GetTickOrder()` function in Lua and in C++ is shown in the code examples below.

```
-- Lua example
function MyLuaUIComponent:GetTickOrder()
    return TickOrder.UI
end
```

```
// C++ example
int MyCppUIComponent::GetTickOrder()
{
    return TICK_UI;
}
```

**Note**
Starting with Lumberyard version 1.11, the `TickEvents::m_tickOrder` variable is deprecated. Changing the value of `m_tickOrder` rather than overriding `GetTickOrder()` earns you a warning. Even so, your component will still tick in the right order.

### Event-Based Programming and Event-Based Polling: Best Practices

Knowing when the tick bus is the right tool and when event-driven programming patterns are the better choice matters.

### Event-Based Polling

Ticking a component every frame to keep watch over other entities is often handy. A `LookAt` camera component, for example, is typically written to tick each frame, grab the target entity's transform, and adjust its own transform to match.

### Event-Based Programming

The more event-driven route in Lumberyard is to use the `TransformBus` to watch the target entity for transform changes in a fully event-driven way. As long as the target entity stays put, no work happens and no polling is needed. The moment the target entity moves, the `LookAt` component updates its own entity's transform to suit.

### Use Notifications to Make Your Components Easy to Use

While authoring a component, try to foresee what components depending on yours will need. Put a notification bus to work exposing the right notifications for your component. Doing so lets others write code that consumes your components' services in a faster, more scalable manner.

For more best practices, see [Components and EBuses: Best Practices](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-pg-components-ebuses-best-practices.md).


Prerequisites: [owning Tick Bus and Components context](overview.md).
