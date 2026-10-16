# Using EBuses in Lua: Noncomponent Notifications, Sending Events to a Component

<a id="source-noncomponent-notifications"></a> <a id="source-sending-events-to-a-component"></a>

A handful of the event buses exposed to Lua have no component behind them. The system's tick bus, for instance, is not a component bus and therefore needs no entity ID. It reports both how much time has elapsed since the previous engine tick and the present time point. To reach this data, author a script that defines the `OnTick()` function and constructs the handler. That handler is notified by the system on every engine tick.

The following example shows how to register with the tick bus.

```
local TestScript = { }
function TestScript:OnActivate()
    -- Inform the tick bus that you want to receive event notifications
    self.tickBusHandler = TickBus.CreateHandler(self)
    self.tickBusHandler:Connect()
end

-- This callback is called every frame by the tick bus after this entity activates
function TestScript:OnTick(deltaTime, timePoint)
    -- Add script to be executed every frame here...
end

function TestScript:OnDeactivate()
    -- Inform the tick bus that you no longer want to receive notifications
    self.tickBusHandler:Disconnect()
end

return TestScript
```

**Note**
Rather than invoking `CreateHandler` and then `Connect` on the resulting handler, you can reach for the Lua shortcut `TickBus.Connect`. The `Connect` function builds a handler and wires it to the bus automatically, using the syntax below.

```
handler = TickBus.Connect(handlerTable[, connectionId])
```

### Sending Events to a Component

Beyond listening for component notifications, a script occasionally needs to drive components. You do that by dispatching events to them through the `Event` table and invoking the functions defined on it. In the sample script below, an event is dispatched to the **Spawner** component instructing it to spawn a dynamic slice via the `Spawn()` function. For any `Event` function, the first argument is always the listener ID you are targeting; the rest of the arguments come after it.

The following example shows how to send EBus events.

```
local SpawnerScript = { }
function SpawnerScript:OnActivate()
    SpawnerComponentRequestBus.Event.Spawn(self.entityId)
end

return SpawnerScript
```

Certain event-sending functions hand back values you can request. The script below leans on a `TransformBus` to read the entity's current local transform with `GetLocalTM()`, which yields a transform object. That object is kept in a variable on the main script table. `TransformBus` is then called once more to snap the object's transform back to the identity.

The following example shows how to use the transform bus.

```
function samplescript:OnActivate()

    -- Retrieve the object's local transform and store it for later use
    self.myOldTransform = TransformBus.Event.GetLocalTM(self.entityId)

    -- Reset the object's local transform to the identity matrix
    TransformBus.Event.SetLocalTM(self.entityId, Transform.CreateIdentity())
end
```


Prerequisites: [owning section or bus context](order-of-component-activation.md).
