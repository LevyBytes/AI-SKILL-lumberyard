# Using EBuses in Lua

<a id="source-using-ebuses-in-lua-writing-lua-scripts-adding-lua-scripts-to-component-entities-network-binding-properties-"></a> <a id="source-overview"></a> <a id="source-using-ebuses-in-lua"></a> <a id="source-using-ebuses-in-lua-1"></a> <a id="source-order-of-component-activation"></a> <a id="source-communicating-with-components"></a>

Through their interfaces, components let scripts push data to them and get notified when particular actions occur. To set this up in Lua, you build two kinds of objects: senders and handlers. Each one is a front end to an EBus, the messaging system that the Lumberyard Engine relies on heavily. A sender, once built, can invoke functions whose effect is to relay data into a component. A handler, once built, lets the component invoke specific functions that your Lua script has defined. Both senders and handlers are constructed against an entity ID. By supplying that entity ID, you can reach components living on entities other than the one currently executing the script. Every main script table exposes an `entityId` field holding the ID of the entity the script is bound to. Additional entity IDs can be handed to the script by way of the `Properties` interface.

### Order of Component Activation

When you reason about the activation ordering of Lua components, keep these points in mind:
+ Every C++ component activates first; only afterward do the Lua components activate.
+ Should an entity carry several Lua components, which one activates first is undefined.

### Communicating with Components

By building a handler object, a Lua script tells a component on an entity to invoke the script's handler functions as particular events fire. As an illustration, the first sample further down builds a Spawner notification bus handler the moment `OnActivate()` runs. That instructs the spawner component on the script's entity to fire the `OnSpawnBegin()`, `OnSpawnEnd()`, and `OnEntitySpawned()` functions each time the spawner instantiates a fresh dynamic slice. Later, inside `OnDeactivate`, the handler is deliberately disconnected and reset to nil. Doing so avoids burning processing time while the script's entity is inactive. For as long as the entity stays active, the spawner component invokes those functions at the right moments.

The following code example shows a spawner component handler.

```
local SpawnerScriptSample = { }

function SpawnerScriptSample:OnActivate()
    -- Register our handlers to receive notification from the spawner attached to this entity.
    if( self.spawnerNotiBusHandler == nil ) then
        self.spawnerNotiBusHandler = SpawnerComponentNotificationBus.CreateHandler(self, self.entityId)
    end
end

-- This handler is called when we start spawning a slice.
function SpawnerScriptSample:OnSpawnBegin(sliceTicket)
    -- Do something so we know if/when this is being called
    Debug.Log("Slice Spawn Begin")
end

-- This handler is called when we're finished spawning a slice.
function SpawnerScriptSample:OnSpawnEnd(sliceTicket)
    -- Do something so we know if/when this is being called
    Debug.Log("Slice Spawn End")
end

-- This handler is called whenever an entity is spawned.
function SpawnerScriptSample:OnEntitySpawned(sliceTicket, entityId)
    -- Do something so we know if/when this is being called
    Debug.Log("Entity Spawned: " .. tostring(entityId) )
end

function SpawnerScriptSample:OnDeactivate()
    -- Disconnect our spawner notificaton 
    if self.spawnerNotiBusHandler ~= nil then
        self.spawnerNotiBusHandler:Disconnect()
        self.spawnerNotiBusHandler = nil
    end
end

return SpawnerScriptSample
```
