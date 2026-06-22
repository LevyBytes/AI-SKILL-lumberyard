# Input, Input Component Ebus Interface, Instantiating A Slice, Working With Component Entities ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Input; Input Component EBus Interface; Instantiating a Slice; Working with component entities; Legacy Terrain level component; TerrainDataRequestBus API; Lua Script; Network Binding; PhysX Ball Joint component; PhysX Fixed Joint component.

## Input

### Input

Binding raw input to events in your game is what the **Input** component lets you do. The **Input** component points at an `.inputbindings` file, which ties a collection of inputs (coming from a mouse, keyboard, game controller, and the like) to an event.

For instance, you could attach the **Input** component to an entity and state inside the `.inputbindings` file that pressing the keyboard spacebar makes the entity rotate.

**Note**
Working with inputs depends on enabling the [Input Management Framework](gems-system-gem-input.md) gem along with the [Starting Point Input](gems-system-starting-point-input.md) gem. For details, see [Add modular features and assets with Gems](gems-system-gems.md).

**Topics**
+ [Input Properties](#component-input-configuration-properties)
+ [Working with the Input Component](working-with-the-input-component.md)
+ [Input Component EBus Interface](component-input-event-bus-interface.md)

### Input Properties

![]

These are the properties on the **Input** component.

****

| Name | Description |
| --- | --- |
| Input to event bindings | Points at an `.inputbindings` file that lays out the bindings of raw input to events. |
| Input contexts | A string naming the valid context(s) for the `.inputbindings` file.  The default context is an empty string `""`. It goes active either when something deliberately puts it at the very top of the context stack, or whenever that stack has been left empty.  Use this parameter to set which context asset binding the component has available. It comes in handy when you want the component to flip between different input events. For a worked example of contexts, see [Input Request Bus](component-input-event-bus-interface.md#component-input-request-bus).  No input event bus (EBus) messages get generated while the **Console** window stays open. |

## Input Component EBus Interface

### Input Component EBus Interface

Input subcomponents are objects whose lifetime matches that of components, and they have to override `Activate` and `Deactivate`.

```
//////////////////////////////////////////////////////////////////////////
// InputSubComponent
void Activate(const AZ::InputEventNotificationId& channelId) override;
void Deactivate(const AZ::InputEventNotificationId& channelId) override;
```

The `GameplayNotificationBus` is what you use to work alongside the `InputSubComponent`. For details, see [GameplayNotifications](component-entity-system-gameplay-bus.md#component-entity-system-gameplay-bus-gameplaynotifications).

Example Lua scripts and code live in the `lumberyard_version\dev\Gems\StartingPointInput\Assets\Scripts\Input` directory.

### Input Event Notification Bus

Reach for the notification functions below on the event notification bus interface to talk to the other components in your game.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

###

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| OnPressed | Sent when an input climbs past the threshold. | Float | None | Yes |
| OnHeld | Sent while an input keeps climbing past the threshold. | Float | None | Yes |
| OnReleased | Sent once an input drops back below the threshold. | Float | None | Yes |

**Example**

```
local held =
{
    Properties =
    {
        IncomingInputEventName = "",
        OutgoingGameplayEventName = "",
    },
}

function held:OnActivate()
    local inputBusId = InputEventNotificationId(self.Properties.IncomingInputEventName)
    self.inputBus = InputEventNotificationBus.Connect(self, inputBusId)
end

function held:OnHeld(floatValue)
    GameplayNotificationBus.Event.OnEventUpdating(GameplayNotificationId(self.entityId, self.Properties.OutgoingGameplayEventName), floatValue)
end

function held:OnReleased(floatValue)
    GameplayNotificationBus.Event.OnEventEnd(GameplayNotificationId(self.entityId, self.Properties.OutgoingGameplayEventName), floatValue)
end

function held:OnDeactivate()
    self.inputBus:Disconnect()
end

return held
```

### Input Request Bus

Reach for the functions below on the input request bus interface to talk to the other components in your game.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| PushContext | Pushes a fresh context onto the stack, where it becomes the active one. | String | None | Yes |
| PopContext | Takes the top context off the input context stack. | None | None | Yes |
| PopAllContexts | Empties the context stack, leaving the active context as the empty string: `""` | None | Empty string | Yes |
| GetCurrentContext | Hands back the context sitting at the top of the stack. When the stack is empty, hands back: `""` | None | String | Yes |

**Example Input Contexts**
The **Input contexts** parameter lets you set which context asset binding is on hand. As an example, you can flip contexts so that an underwater character receives input events distinct from those on the ground.
For instance, on the **Input** component you might set **Input contexts** like an empty string, `"under water`", and `"run"`. Once you add a **Lua** component to the entity, you can name the various **Input contexts**, `"under water"`, and `"run"` within your Lua script.
What this means is that as your Lua script runs, it informs the **Input** component which context to apply.

```
local foo
{
    Properties =
    {
        Context {default = "", description = "A context to push onto the input stack. Like console, or UI, or turret, under water, etc."},
    }
}

function foo:OnActivate()
    -- by default the context is blank ""
    InputRequestBus.Broadcast.PushContext(self.Properties.Context) -- context stack is now 1)user defined property
    InputRequestBus.Broadcast.PushContext("under water") -- context stack is now 1)user defined property, 2) "under water"
    Debug.Log(InputRequestBus.Broadcast.GetCurrentContext()) -- prints "under water"
    InputRequestBus.Broadcast.PushContext("run") -- context stack is now 1)use defined property, 2) "under water", 3) "run"
    InputRequestBus.Broadcast.PopContext() -- context stack is now 1)user defined property, 2) "under water"
    InputRequestBus.Broadcast.PopAllContexts() context stack is now empty
end

return foo
```

## Instantiating a Slice

### Instantiating a Slice

Bringing an instance of a slice into your level is what's meant by instantiating a slice.

**To instantiate a slice**
+ Do one of the following:
  + In the viewport, right-click and choose **Instantiate slice**. In the **Pick Slice** dialog box, select a slice, and then click **OK**.
  + Drag a slice asset out of the [**Asset Browser**](asset-browser-intro.md) and into the viewport. The slice gets instantiated wherever you drop it.

## Working with component entities

### Working with component entities

Building game elements in a modular, intuitive way is what the component entity system makes possible. That system operates at the system level as well as the entity level. It draws on reflection, serialization, messaging through the event bus (EBus), fully cascading prefabs (slices), plus the ability to drag-and-drop and edit entities and their components inside Lumberyard Editor.

Lean on the Lumberyard Editor tools below to smooth out your workflow with the component entity system.
+  [Entity Outliner](component-entity-outliner.md)
+  [Entity Inspector](component-entity-inspector.md)

**Note**
The component entity system supersedes the (now legacy) [Object and Entity System] found in the *Amazon Lumberyard Legacy Reference*.

Look over the topics below to learn how to add components to entities and tailor their properties within Lumberyard Editor.

For guidance on building your own custom components in code, see [Programmer's Guide to Entities and Components](component-entity-system-pg-intro.md).

**Topics**
+ [Entity Outliner](component-entity-outliner.md)
+ [Entity Inspector](component-entity-inspector.md)
+ [Working with Components](component-working.md)
+ [Working with Slices](component-slices.md)
+ [Component Reference](component-components.md)
+ [Converting Entities with the Legacy Converter](component-entity-data-converter.md)
+ [Programmer's Guide to Entities and Components](component-entity-system-pg-intro.md)
+ [Gameplay Bus](component-entity-system-gameplay-bus.md)
+ [Reflecting Lumberyard Classes, Methods, and EBus Interfaces](component-entity-system-reflection-intro.md)

## Legacy Terrain level component

### Legacy Terrain level component

Switching on the legacy terrain system is what the **Legacy Terrain** level component does. The component behaves like a switch. Add the **Legacy Terrain** level component to a level and terrain shows up and becomes editable. Take the **Legacy Terrain** level component back out of the level and terrain disappears and can no longer be edited. Adding or removing the Legacy Terrain level component does no harm to your data. The existing terrain heightmap and texture data stays whole even after the **Legacy Terrain** level component leaves the level.

**Note**
Because the **Legacy Terrain** component is a *level component*, you add it to the level by way of the **Level Inspector**.

![The Legacy Terrain level component for Lumberyard.]

**To enable the Legacy Terrain system in a level**

1. Within the Lumberyard Editor, bring up the **Level Inspector** by clicking its tab, or by selecting **Level Inspector** under **Tools** on the main menu bar.

1. From the **Level Inspector**, choose **Add Component**. Within the components list, choose **Legacy Terrain**.

The terrain shows up in the **Perspective** view.

**Note**
Since it is merely a switch that turns on the legacy terrain system, the **Legacy Terrain** level component carries no properties.

### Resize legacy terrain

A *heightmap*, which is a gray scale texture holding elevation data, together with a *meters per texel* property is what sets the terrain size. The meters per texel property fixes how texels in the heightmap relate to terrain size in world space. A **1024** x **1024** heightmap at **1** meter per texel yields a terrain measuring 1.024 square kilometers. Each heightmap texel maps to one square meter of terrain.

![Resize Terrain options in Lumberyard.]

**To resize terrain**

1. From the Lumberyard Editor main menu bar, bring up the **Terrain Editor** by selecting **Terrain Editor** under **Tools** on the main menu bar.

1. On the **Terrain Editor** main menu bar, select **Resize Terrain** from the **Modify** menu.

1. Choose from the lists to fix the **Heightmap Resolution** and **Meters Per Texel** properties for the legacy terrain.

### Generate a legacy terrain texture

Lumberyard Editor is where terrain textures for the legacy terrain system get generated.

![Generate Terrain Texture options in Lumberyard.]

**To generate a legacy terrain texture**

1. Within the Lumberyard Editor main menu bar, choose the **Game** menu.

1. Under the **Game** menu, choose the **Terrain** group, then **Generate Terrain Texture**.

1. Pick one of the **Texture Dimensions** options in the **Generate Terrain Texture** window and choose **OK**.

### Use PhysX or legacy physics with legacy terrain

When your project relies on legacy physics components, the terrain and physics entities interact with no extra setup needed.

When your project relies on the PhysX system, you have to add a **PhysX Terrain** level component so PhysX entities can interact with the terrain. You add the **PhysX Terrain** level component within the **Level Inspector**, right alongside the **Legacy Terrain** level component.

![Add a PhysX Terrain component in Lumberyard.]

**To enable PhysX with the Legacy Terrain system in a level**

1. Within the Lumberyard Editor, bring up the **Level Inspector** by clicking its tab, or by selecting **Level Inspector** under **Tools** on the main menu bar.

1. Choose **Add Component** in the **Level Inspector** and select **PhysX Terrain** from the components list.

**Important**
For historical reasons, the **PhysX Terrain** component can be added to the level through the **Entity Inspector**, but this is **not** recommended. That path remains only for compatibility's sake. The **PhysX Terrain** component should never be instantiated more than once within a level. Going forward, and for new projects, use the **Level Inspector** to add the **PhysX Terrain** level component to the level.

## TerrainDataRequestBus API

### TerrainDataRequestBus API

Shipping first in Lumberyard release 1.24, `TerrainDataRequestBus` exposes an EBus interface for querying *a terrain* system. Because it sits behind this bus, you can substitute one terrain implementation for another with ease. Under the hood, the **Legacy Terrain** level component relies on the `TerrainDataRequestBus` API.

This EBus uses a single address with a single handler. As a result, no more than one component offering the `TerrainService` service may be live at the same moment.

Provided by the [Legacy Terrain Gem](gems-system-gem-legacy-terrain.md), the [Legacy Terrain level component](component-legacy-terrain.md) acts as a `TerrainService` provider and is therefore able to respond to requests sent over the `TerrainDataRequestBus`.

You can find the header for this bus at: *`lumberyard_version`*`/Code/Framework/AzFramework/AzFramework/Terrain/TerrainDataRequestBus.h`.

Everything terrain-related that used to live in *`lumberyard_version`*`/Code/CryEngine/CryCommon/I3DEngine.h` and *`lumberyard_version`*`/Code/CryEngine/CryCommon/ITerrain.h` is now superseded by the `TerrainDataRequestBus` API. Those earlier APIs carry deprecation markers together with pointers to the new replacement. Below is a sample drawn from `I3DEngine.h`:

**I3DEngine.h GetTerrainElevation()**

```

//! LUMBERYARD_DEPRECATED(LY-107351) Use AzFramework::Terrain::TerrainDataRequestBus::GetHeight*(Sampler::BILINEAR) instead.
// Summary:
//     Gets the interpolated terrain elevation for a specified location.
// Notes:
//     All x,y values are valid.
// Arguments:
//     x                        - X coordinate of the location
//     y                        - Y coordinate of the location
// Return Value:
//     A float which indicate the elevation level.
virtual float GetTerrainElevation(float x, float y, int nSID = DEFAULT_SID) = 0;
```

### Notes on thread safety

Multi-threaded use was a design goal for `TerrainDataRequestBus`. To get good thread-safe performance out of the API, keep the following guidance in mind.

**For loops running outside of the Main thread**

**Unsafe and Fast (Bad)**
Switching levels or stepping in and out of Game Mode triggers creation and destruction of the **Legacy Terrain** level component on the Main thread, as shown in the snippet below.

```

auto terrain = AzFramework::Terrain::TerrainDataRequestBus::FindFirstHandler();
for ()
{
    float height = terrain->GetHeightFromFloats(x,y);
    //Do something.
}
```

**Safe and Slow (Better)**
Each call against a thread-safe EBus in the following snippet acquires and releases its internal mutex on every invocation.

```

for ()
{
    float height = 0.0f;
    AzFramework::Terrain::TerrainDataRequestBus::Broadcast(height,
        &AzFramework::Terrain::TerrainDataRequest::GetHeightFromFloats,x,y,
        AzFramework::Terrain::TerrainDataRequest::Sampler::BILINEAR);
    //Do something.
}
```

**Safe and Fast (Best)**
Here, `EnumerateHandlers` takes the EBus mutex a single time so your code can run, then releases that mutex once the work has finished.

```

auto enumerationCallback = [&](AzFramework::Terrain::TerrainDataRequests* terrain) -> bool
{
    float height = terrain->GetHeightFromFloats(x,y);
    //Do something.

// Only one handler should exist.
    return false;
}
AzFramework::Terrain::TerrainDataRequestBus::EnumerateHandlers(enumerationCallback);
```

**A lock-less alternative**
If you decide when threads or jobs begin and end, a lock-free approach is to derive from `TerrainDataNotificationBus` and halt or resume your threads/jobs in response to one of these callbacks:
**`AzFramework::Terrain::TerrainDataNotificationBus`**

```

virtual void OnTerrainDataCreateBegin() {};
virtual void OnTerrainDataCreateEnd() {};

virtual void OnTerrainDataDestroyBegin() {};
virtual void OnTerrainDataDestroyEnd() {};
```

**Fast and safe, assuming proper usage of `TerrainDataNotificationBus`**
Provided no thread or job is ever active while the legacy terrain system is built or torn down, the case below is both safe and fast:

```

auto terrain = AzFramework::Terrain::TerrainDataRequestBus::FindFirstHandler();
for ()
{
    float height = terrain->GetHeightFromFloats(x,y);
    //Do something.
}
```

## Lua Script

### Lua Script

When you want to attach custom Lua logic to an entity as a Lua script, reach for the **Lua Script** component. For details on the **Lua Script** component and how to author Lua scripts, see [Writing Lua Scripts](lua-scripting-intro.md).

## Network Binding

### Network Binding

By attaching the **Network Binding** component, you flag an entity as eligible for replication over the network. It plugs into the NetBindable interface so it can invoke the functions declared there.

## PhysX Ball Joint component

### PhysX Ball Joint component

The **PhysX Ball Joint** component lets you build a dynamic ball joint that pins an entity to the joint while leaving it free to spin about the joint's y- and z-axes.

### PhysX Ball Joint component properties

![[Properties of the PhysX Ball Joint component]]

**Local Position**
Set where the joint sits relative to the entity transform.

**Local Rotation**
Set how the joint is rotated relative to the entity transform.

**Lead Entity**
Set the parent entity that drives the joint.

**Breakable**
Once turned on, the joint snaps when enough force hits it. Turning on **Breakable** reveals the **Maximum Force** and **Maximum Torque** properties.
A **PhysX Rigid Body** component with its **Compute Mass** property enabled can end up with very large mass values. When either the entity holding the joint component or the leader entity has **Compute Mass** on, the **Maximum Force** and **Maximum Torque** properties may need quite high values to keep from breaking.

**Maximum Force**
With **Breakable** on, set the greatest force the joint can take before it snaps. Valid values run from **0.01** up to **Infinity**.

**Maximum Torque**
With **Breakable** on, set the greatest torque the joint can take before it snaps. Valid values run from **0.01** up to **Infinity**.

**Display Setup in Viewport**
When on, the viewport draws a cone showing the ball joint's orientation and limits plus a line marking the link between the joint and its leader. The **Y axis angular limit** and the **Z axis angular limit** determine the cone's shape.

**Select Lead on Snap**
When on, snapping the joint onto an entity in component mode designates that entity as the **Lead Entity**. The entity that holds the joint component is left out of this.

**Lead-Follower Collide**
When on, the lead entity and the follower entity (the one carrying the joint component) collide.

**Limit**
When on, angular limits bound the lead entity's motion about the joint axes. Turning on **Limit** reveals the **Soft Limit**, the **Y axis angular limit**, and the **Z axis angular limit** properties.

**Soft Limit**
When on, the lead entity's motion about the joint axes is permitted to go past the set limit. With **Soft Limit** enabled, rotating the lead entity beyond the limit makes its motion act like a spring, slowing and then springing back toward the limit. Turning on **Soft Limit** reveals the **Damping** and **Stiffness** properties.

**Damping**
With **Soft Limit** on, the spring's drive relative to the follower's velocity while it sits outside the rotation limit. Valid values run from **0.001** up to **1000000.0**.

**Stiffness**
With **Soft Limit** on, the spring's drive relative to the follower's position while it sits outside the rotation limit. Valid values run from **0.001** up to **1000000.0**.

**Y axis angular limit**
How far rotation about the joint's y-axis is allowed when **Limit** is on. Valid values run from **0.1** up to **180.0**.

**Z axis angular limit**
How far rotation about the joint's z-axis is allowed when **Limit** is on. Valid values run from **0.1** up to **180.0**.

**Edit**
Clicking this switches on component edit mode. While in component edit mode, every component is locked except the **PhysX Ball Joint** component. You can edit the **PhysX Ball Joint** component's properties in **Perspective**. Hit **Tab** to step through the component edit modes. Click **Done** to leave component mode.

## PhysX Fixed Joint component

### PhysX Fixed Joint component

The **PhysX Fixed Joint** component lets you build a dynamic fixed joint that pins an entity to the joint with zero degrees of freedom on any axis.

### PhysX Fixed Joint component properties

![[Properties of the PhysX Fixed Joint component]]

**Local Position**
Sets where the joint sits relative to the entity transform.

**Local Rotation**
Sets the joint's rotation relative to the entity transform.

**Lead Entity**
Names the parent entity that will drive the joint.

**Breakable**
With this on, enough force will break the joint. Turning **Breakable** on reveals the **Maximum Force** and **Maximum Torque** properties.
A **PhysX Rigid Body** component with **Compute Mass** turned on can end up with a very large mass. When either the entity holding the joint component or the leader entity has **Compute Mass** on, you may need very high **Maximum Force** and **Maximum Torque** values to keep the joint from breaking.

**Maximum Force**
With **Breakable** on, sets how much force the joint withstands before it breaks. Valid values range from **0.01** to **Infinity**.

**Maximum Torque**
With **Breakable** on, sets how much torque the joint withstands before it breaks. Valid values range from **0.01** to **Infinity**.

**Display Setup in Viewport**
With this on, a line is drawn to show how the joint connects to its leader.

**Select Lead on Snap**
With this on, snapping the joint onto an entity in component mode makes that entity the **Lead Entity**. The operation skips the entity that holds the joint component.

**Lead-Follower Collide**
With this on, the lead entity and the follower entity (the one carrying the joint component) will collide.

**Edit**
Clicking this turns on component edit mode. While in it, every component is locked apart from the **PhysX Ball Joint** component, whose properties you can edit in **Perspective**. Cycle through the component edit modes with **Tab**. Exit component mode by clicking **Done**.
