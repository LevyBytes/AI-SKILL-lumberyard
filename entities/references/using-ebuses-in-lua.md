# Using Ebuses In Lua, Writing Lua Scripts, Adding Lua Scripts To Component Entities, Network Binding Properties ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using EBuses in Lua; Writing Lua Scripts; Adding Lua Scripts to Component Entities; Network Binding Properties; Lumberyard Editor Interface; Working with Diffuse Maps; Testing your Amazon GameLift Integration; Networking Architecture.

## Using EBuses in Lua

### Using EBuses in Lua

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

### Noncomponent Notifications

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

### Communicating with Components Attached to Other Entities

Events and handlers can also reach components sitting on different entities. The next example names a parent entity in the properties table and asks for its transform, which lets the script copy another entity's transform onto itself.

```
local ParentScriptSample = {
    Properties = {
        ParentEntity = {default = EntityId()}
    }
}

function ParentScriptSample:OnActivate()
    if self.Properties.ParentEntity:IsValid() then
        self.entityBusHandler = EntityBus.Connect(self, self.Properties.ParentEntity)
    end
end

function ParentScriptSample:OnEntityActivated()
    local parentTransform = TransformBus.Event.GetLocalTM(self.Properties.ParentEntity)
    TransformBus.Event.SetLocalTM(self.entityId, parentTransform)
end

return ParentScriptSample
```

**Important**
When a Lua script bound to one entity must pull data from a second entity, have that script subscribe to the target entity's `OnEntityActivated` event. Hold off on requesting the data until the target entity has activated; request it sooner and your script may come back with nil.

## Using AZStd::vector and AZStd::array

In Lua, vectors and arrays act much like tables, aside from a couple of restrictions. Both vector and array share the capabilities below.

**Length Operator `#`**
Prefix a collection's name with the length operator `#` to read how many elements it holds, as shown next.

```
#myCollection
```

**Indexing \[\]**
Reach the items in a collection through square-bracket indexing, per the syntax below. As with Lua tables, indexing starts at 1.

```
myCollection[index]
```

`Vector` additionally exposes these methods for changing the collection.

**push\_back**
Append an element to the vector with the `push_back` method, as the example below shows.

```
myCollection:push_back(5)
```

**pop\_back**
Drop the vector's final element with the `pop_back` method, as the example below shows.

```
myCollection:pop_back()
```

**clear**
Empty the vector entirely with the `clear` method, as the example below shows.

```
myCollection:clear()
```

## Using AZStd::any

Any Lua primitive other than tables can be handed to a bus or function that accepts `AZStd::any` as a parameter (`GameplayNotificationBus::OnEventBegin`, for example). Types reflected from C++ are fair game too (vectors or `EntityId` values, for instance). Passing a value as an `any` requires no special syntax—just call the bus or function.

The following example shows the use of `AZStd::any`.

```
GameplayNotificationBus.Broadcast.OnEventBegin(self.eventId, "The value I'd like to pass to the handler")
```

## Writing Lua Scripts

### Writing Lua Scripts

**Topics**
+ [Learning Lua](#lua-scripting-resources-general)
+ [Learning Lua in Lumberyard](#lua-scripting-resources-ly)
+ [Adding Lua Scripts to Component Entities](lua-scripting-intro-add-script-to-component.md)
+ [Basic Structure of a Component Entity Lua Script](lua-scripting-ces-basic-structure-of-a-component-entity-lua-script.md)
+ [Properties Table](lua-scripting-ces-properties.md)
+ [Network Binding Properties](lua-script-networking-binding.md)
+ [Using EBuses in Lua](lua-scripting-ces-using-ebuses.md)
+ [Lua Editor](lua-editor-debugger.md)
+ [Debugging Lua Scripts](lua-scripting-ces-debugging-scripts.md)
+ [The Lua Environment (Advanced)](lua-scripting-ces-the-lua-environment.md)
+ [Component Entity Lua API Reference](lua-api.md)

Lumberyard's Lua support lets you iterate on your game project rapidly. Lua is a fast, lightweight, embeddable scripting language with plenty of power. As you build out fresh gameplay and game systems, your edits take effect right away, with no need to recompile source.

### Learning Lua

To pick up the Lua language on its own, the [lua.org] site makes a solid starting point.
+ [Official Lua Documentation] – A hub for Lua information, including a [Getting started] page.
+ [Programming in Lua] – A go-to text for easing into Lua programming.
+ [Lua 5.1 Reference Manual] – Documents every function Lua ships with by default.

### Learning Lua in Lumberyard

Once you've worked through this walkthrough on writing Lua scripts for the component entity system, deepen your Lumberyard Lua knowledge with the resources below.
+ For information on Lumberyard's built-in Lua editor, see [Lua Editor](lua-editor-debugger.md).
+ For sample Lua [scripts], see the Lumberyard `\dev\SamplesProject\Scripts` directory and its subdirectories.
+ For information about Lua API operations in Lumberyard, see the [Component Entity Lua API Reference](lua-api.md).
+ For information about the Lumberyard EBus, see [Working with the Event Bus (EBus) system](ebus-intro.md).

## Adding Lua Scripts to Component Entities

### Adding Lua Scripts to Component Entities

With the **Lua Script** component, Lumberyard gives you a straightforward way to attach scripting behavior to your game entities. Here is how to do that from Lumberyard Editor.

**To add a Lua script to a component entity in Lumberyard Editor**

1. Bring up the **Entity Inspector** view pane, then pick the entity out in the viewport.

1. Choose **Add Component**, then go to **Scripting**, **Lua Script**.
![[Click Add Component]]

1. Move down to the **Scripting** section and choose **Lua Script**.
![[Click Lua Script]]

1. The inspector now shows a **Lua Script** component. With the file selection button (**...**), browse the file hierarchy and pick the Lua script you intend to use.
![[Lua Script component]]

Point this at either a `.lua` file, which is the original in plain text, or a `.luac` file, a precompiled build of the script; behavior should match either way. Favor the precompiled form, since it loads quicker and tends to be smaller. That said, fall back to `.lua` files whenever you hit trouble.

1. With the script loaded, click **Edit Script** (**{}**) to open the Lua IDE and edit your script.

## Network Binding Properties

### Network Binding Properties

Network binding only works once you have a [Creating a NetBindable Component](network-replicas-binding.md).

### Properties

To set up network binding on a property, attach a `netSynched` table to that variable's description inside the `Properties` table.

```
local ExampleScript = {
    Properties = {
        Speed = {
            default = 0,   -- Supports numbers, strings, booleans, and nils for net bindings.
            min = 0,
            max = 100,
            step = 1,
            description = "Speed in m/s for the ...",

-- If this table is missing, it is assumed the value is not networked.
            netSynched =
            {
                -- Optional fields
                OnNewValue = <function> -- OnNewValue is called whenever the property has a
                                        -- new value. OnNewValue accepts one parameter,which
                                        -- is the entity table for the instance that changed.

-- The following flags are mainly here for debugging and profiling convenience.
                Enabled = true          -- Controls whether the field is network enabled. If
                                        -- missing, assumes true.
                ForceIndex = [1..32]    -- Profiling helper tool to force a property to use a
                                        -- specific DataSet to make understanding what data is
                                        -- being used where easier.
            }``
        }
    }
}
return ExampleScript
```

Once a property carries networking, any edit to it propagates over the network.

### RPCs

To surface RPCs to scripts, add a new table within the component table but outside the properties table, as the example below illustrates.

```
local ExampleScript = {
    Properties = {
        -- ...
    },

-- Table of remote procedure calls (RPCs) that the script wants to implement.
    NetRPCs =
    {
        RPCNoParam = {
            OnMaster = <function> -- The function to be called on the Primary Script.
                                  -- The function should return a bool value that
                                  -- indicates whether or not proxy components can
                                  -- execute the RPC on themselves. Required.
            OnProxy = <function>  -- The function to be called on the Proxy Script.
                                  -- This function is optional and can be excluded if
                                  -- the master never allows proxies to execute the function call.
        }
    }
}

return ExampleScript
```

Calling an RPC works the same as calling any other function; the calling script never has to name `OnMaster/OnProxy`. For instance, invoke RPCs as shown below.

```
self.NetRPCs.RPCNoParam()
self.NetRPCs.RPCParam(1.0)
```

## Lumberyard Editor Interface

### Lumberyard Editor Interface

In its default layout, Lumberyard Editor presents the panels and toolbars below:

![[Use the Lumberyard Editor interface to learn about the different panels and tools in the default layout.]]

1. **Entity Outliner** – The component entities present in the current level are listed in the **Entity Outliner**. For more information, see [Entity Outliner](component-entity-outliner.md).

1. **Asset Browser** – Your assets appear in the **Asset Browser** as a tree view mirroring your assets directory. For more information, see [Asset Browser](asset-browser-intro.md).

1. **Perspective** – The game environment shows up in the 3D viewport window, where you can view, create, and work with assets. For more information, see [Using the Viewport](lumberyard-editor-viewport.md).

1. **Entity Inspector** – By default the right pane holds the **Entity Inspector** view, where you add components and entities and adjust their settings and properties. For more information, see [Entity Inspector](component-entity-inspector.md).

1. **Top Toolbar** – Quick access to the functions and features used most often lives in the top toolbar, which is customizable. For more information, see [Using the Top Toolbar](lumberyard-editor-toolbars.md).

1. **Console** – Through the console window you type commands that change your game's settings or run functionality, such as joining a server or banning a player. It also surfaces warnings and errors for your game level, like missing textures and models. Reach the console in-game by pressing the tilde (**~**) key. For more information, see [Using the Console Window](console-intro.md).

1. **Bottom Toolbar** – The **Go to position** button on the bottom toolbar moves you to an exact X, Y, and Z spot in the viewport. To jump above the terrain, set the X, Y, and Z values to 1024, 1024, and 34. For more information, see [Using the Bottom Toolbar](lumberyard-editor-toolbar-bottom.md).

## Working with Diffuse Maps

### Working with Diffuse Maps

As light reaches a surface it parts into two paths: a portion bounces off the surface at once, while the remainder penetrates the surface and refracts. That refracted light may be absorbed or scattered below the surface and then leave again at a new angle. This absorbed, refracted light is what gives an object its diffuse color.

The diffuse color sets how bright a surface reads when a white light source at full 100% intensity hits it directly. In physical terms, it states what fraction of each RGB component survives absorption as light scatters beneath the surface.

Mapping a texture to the diffuse color is much like laying an image across the object's surface. If you want a wall object made of brick, for instance, you'd pick an image file showing a brick photograph. Every object always needs a diffuse map.

The diffuse map shouldn't carry any lighting, shading, or shadow information, since Lumberyard adds all of that dynamically. Pre-baked ambient occlusion (AO) is occasionally needed, and it goes into a dedicated AO map within the diffuse channel of the Detail Map. See [Working with Detail Maps](mat-maps-detail-intro.md) for more.

You can pair diffuse maps with other texture maps, like ambient occlusion maps and cavity maps, to add more definition.

### Diffuse Mapping Best Practices
+ Steer clear of textures so light or so dark that they demand heavy color compensation.
+ Give metal objects a black diffuse color, though rusty metal does call for a bit of diffuse color.
+ Darken cracks and holes by painting them or using occlusion mapping.
+ Use crisp colors and contrast to mark out shape variations and break up the image.
+ Build UV maps that strike a fair balance between using space well and avoiding stretching.

## Testing your Amazon GameLift Integration

### Testing your Amazon GameLift Integration

Ahead of standing up your first Amazon GameLift fleet, check your integration with **GameLift Local**. GameLift Local ships as part of the GameLift Server SDK download and runs as a Java process.

GameLift Local lets you exercise most of your GameLift integration, matchmaking being the exception. For the full list of details and other limits, consult the complete [Testing Your Integration] documentation in the Amazon GameLift Developer Guide.

The walkthrough below shows how to test **MultiPlayerSample** on Windows.

1. **Start GameLift Local.**

Open a command prompt window, move into the directory that holds the `GameLiftLocal.jar` file, and run it. GameLift Local listens for game-client requests on port 8080 by default. Pick a different port with the `-p` parameter, as the example below shows:

```
   java -jar GameLiftLocal.jar -p 9080
   ```
**Important**
Use the same port in the `gamelift_endpoint` cvar for the game client launcher.

As GameLift Local comes up, logs report that two local websockets opened — one for your game server, one for your game client or the AWS CLI. The logs keep reporting activity on both local servers, including the traffic to and from your game components.

1. **Start the MultiPlayerSample dedicated server.**

Open a fresh command window, move into the directory holding the game server, and launch it with these command-line options:

```
   MultiplayerSampleLauncher_Server.exe +sv_port 33435 +gamelift_start_server +map MultiplayerSample
   ```

Over in the GameLift Local console, log messages confirm that your game server connected to the GameLift Local service, brought up the GameLift Server SDK with `InitSDK()`, and called `ProcessReady()`. On success, you're set to host a game session.
**Tip**
For more on these and other calls, see [GameLift interactions].

1. **Start the MultiPlayerSample client.**

Launch the launcher with these command-line options:

```
   MultiplayerSampleLauncher.exe +sv_port 33435 +gamelift_fleet_id fleet-123 +gamelift_uselocalserver 1 +gamelift_endpoint 127.0.0.1:9080 +gamelift_aws_access_key any_string +gamelift_aws_secret_key any_string +gamelift_region us-west-2
   ```
**Note**
Notice that the `gamelift_uselocalserver` cvar is set to `1` to flag a local server, and the `gamelift_endpoint` cvar points at the local endpoint using the same port that started GameLift Local. Local testing needs no real AWS credentials, so any arbitrary string works for both the access key and the secret key.

## Networking Architecture

### Networking Architecture

### Fundamental Concepts

Lumberyard ships a network layer that handles a broad range of game types across several operating systems without locking developers into any one network topology. Three topologies are open to you: P2P full mesh, client/server, and a hybrid that joins a full mesh network to a client/server network. Gameplay objects can be made either server authoritative or client authoritative.

In what follows, the terms peer and host carry these meanings:

**Peer** - Any network node taking part in a game session.

**Host** - A particular sort of peer, the one that runs the game session. It can sit on one of the game clients or live on a dedicated server.

The states of the various networked game objects stay in sync through GridMate's replication model. A key design element here is the idea of a `horizon`. Rather than holding a full graph of the replication network at every node, GridMate gives each node awareness only of the peers it connects to directly; everything past that is the "horizon." For routing alone, nodes track which replica updates arrive from which peer (upstream), so they know where to forward upstream requests and — for hub nodes — where to push them downstream. In short, a node that gets a request for a replica it doesn't own forwards it upstream.

### GridMate Architecture

The diagram below lays out GridMate's major components and how they relate.

![[GridMate architecture]]

For more, see the pages below.
+ [Carrier](network-carrier.md)
+ [Marshalling](network-marshalling.md)
+ [Sessions](network-session-service.md)
+ [Replicas](network-replicas.md)
+ [Replica Manager](network-replicas-replica-manager.md)
