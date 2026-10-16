# Tick Bus and Components

<a id="source-tick-bus-and-components-exposing-custom-components-to-track-view-for-animation-environment-probe"></a> <a id="source-overview"></a> <a id="source-tick-bus-and-components"></a> <a id="source-tick-bus-and-components-1"></a>

For subscribing to the events that fire each simulation frame, the tick bus is a component's main avenue. Rather than wiring components onto the tick bus, aim to make them run entirely off events. A component that genuinely needs tick-based behavior can implement the tick bus interface's `OnTick` method and stay connected to the tick bus only for as long as it needs to. So that polling-based update patterns don't scale poorly, components ought to keep their time on the tick bus short.

In the old approach, a component might lean on `OnTick` to keep checking state every frame while actually doing real work for only a sliver of that connected time. The better path is to attach to the tick bus only once the state changes and detach the moment processing wraps up. This sits much nearer to event-based programming, where polling either happens in brief bursts or not at all.

Picture, as an illustration, a component that keeps an eye on an entity's state once that entity steps into a trigger. The component should hold off on subscribing to the tick bus until the entity is inside the trigger. The instant the entity leaves the trigger, the component should detach from the tick bus.

The `NavigationComponent` in the example below implements the `OnTick` method.

```
class NavigationComponent
      : public AZ::Component
    , public NavigationComponentRequestBus::Handler
    , public AZ::TickBus::Handler
{
      ...
      
    // TickBus
    virtual void OnTick(float deltaTime, AZ::ScriptTimePoint time);
          
      ...
}
```

For attaching to and detaching from the tick bus, a component runs code along these lines.

```
AZ::TickBus::Handler::BusConnect();
```

```
AZ::TickBus::Handler::BusDisconnect();
```
