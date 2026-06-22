# Physx Hinge Joint Component, Physx Terrain, Random Timed Spawner, River Request Bus Interface ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: PhysX Hinge Joint component; PhysX Terrain; Random Timed Spawner; River Request Bus Interface; Script Canvas; Simple State; Detaching Entities and Slice Instances; Reverting and Forcing Overrides.

## PhysX Hinge Joint component

### PhysX Hinge Joint component

The **PhysX Hinge Joint** component lets you build a dynamic hinge joint that pins an entity to the joint while letting it rotate about the joint's x-axis.

### PhysX Hinge Joint component properties

![[Properties of the PhysX Hinge Joint component]]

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
With this on, three planes appear marking the joint's orientation and limits. The red and green planes mark the **Positive angular limit** and **Negative angular limit**, while the white plane marks the joint's 0 degree rotation. Where the three planes meet is the hinge joint's x-axis. A line shows how the joint connects to the **Lead Entity**.

**Select Lead on Snap**
With this on, snapping the joint onto an entity in component mode makes that entity the **Lead Entity**. The operation skips the entity that holds the joint component.

**Lead-Follower Collide**
With this on, the lead entity and the follower entity (the one carrying the joint component) will collide.

**Limit**
With this on, angular limits constrain how far the lead entity moves around the joint axis. Turning **Limit** on reveals the **Soft Limit**, **Positive angular limit**, and **Negative angular limit** properties.

**Soft Limit**
With this on, the lead entity's movement around the joint axis can push past the set limit. When **Soft Limit** is on and the lead entity rotates beyond the limit, its motion behaves like a spring, slowing and then springing back toward the limit area. Turning **Soft Limit** on reveals the **Damping** and **Stiffness** properties.

**Damping**
With **Soft Limit** on, this is the spring's drive relative to the follower's velocity once it passes the rotation limit. Valid values range from **0.001** to **1000000.0**.

**Stiffness**
With **Soft Limit** on, this is the spring's drive relative to the follower's position once it passes the rotation limit. Valid values range from **0.001** to **1000000.0**.

**Positive angular limit**
With **Limit** on, the positive rotation cap around the joint's axis. Valid values range from **0.1** to **360.0**.

**Negative angular limit**
With **Limit** on, the negative rotation cap around the joint's axis. Valid values range from **0.1** to **360.0**.

**Edit**
Clicking this turns on component edit mode. While in it, every component is locked apart from the **PhysX Ball Joint** component, whose properties you can edit in **Perspective**. Cycle through the component edit modes with **Tab**. Exit component mode by clicking **Done**.

## PhysX Terrain

### PhysX Terrain

**Important**
The PhysX Terrain component and its documentation are legacy pieces kept around for compatibility. On new projects, use the **Legacy Terrain** level component along with the **PhysX Terrain** level component. See [Legacy Terrain level component](component-legacy-terrain.md) for details.

The **PhysX Terrain** component writes out and stores the terrain as an asset loaded at runtime. Any game where physics meets the terrain needs the **PhysX Terrain** component. With it, you might build a terrain collider your entities can hit — picture a barrel that drops to the ground and rolls until it stops.

For more on working with PhysX components, see [Simulating physics behavior with the PhysX system](physx-intro.md).

**Topics**
+ [PhysX Terrain Component Properties](#physx-terrain-component-properties)
+ [Creating a PhysX Terrain Collider](#creating-physx-terrain-collider)

### PhysX Terrain Component Properties

![[PhysX Terrain component properties.]]

| Property | Description |
| --- | --- |
| Collision Layer | Sets which **Collision Layer** the terrain lives on. **Collision Layer** settings are configured in the **PhysX Configuration** window.  See [Configuring the PhysX System](physx-configuration.md). |
| Collision Group | Sets the layer group the terrain collides within. **Collision Group** settings are configured in the **PhysX Configuration** window.  See [Configuring the PhysX System](physx-configuration.md). |
| HeightField Asset | A read-only field naming the height field asset that holds the terrain. You can't change this property. |
| Terrain In Editor | When set, the terrain has physics while you edit. That lets you run raycasts in Lumberyard Editor and inspect them in the PhysX Visual Debugger. For more information, see [Debugger Configuration](physx-configuration-debugger.md). |

### Creating a PhysX Terrain Collider

It's good practice to make a top-level entity in your level and give it the **PhysX Terrain** component. One entity carrying **PhysX Terrain** is all your level needs.

**To create a PhysX Terrain Collider**

1. From Lumberyard Editor, create an entity. See [Creating an Entity](creating-entity.md) for details.

1. Give the entity a name, for instance *terrain*.

1. In the **Entity Inspector**, choose **Add Component** and pick a **PhysX Terrain** component. The terrain collider shows up in the viewport.
**Note**
The entity's **Transform** component is disregarded and has no bearing on where the terrain sits.

1. To let an entity interact with the terrain collider, build a dynamic entity so the two can interact. See [Creating a Dynamic PhysX Entity](component-physx-rigid-body-physics.md#example-creating-dynamic-game-entity) for details.

1. Once your dynamic entity exists, press **Ctrl**+**G** to enter gameplay mode. The dynamic entity drops and then strikes the terrain collider.

1. Press **Esc** to leave gameplay mode.

**Note**
Sometimes a large body crossing the terrain can drag down performance. To get around it, head into [World Configuration](physx-configuration-global.md#physx-configuration-global-world) and turn off **Persistent Contact Manifold**. Having done so, keep the colliders that cross the terrain small.

## Random Timed Spawner

### Random Timed Spawner

****

| --- |
| This feature is in [preview] release and is subject to change.  |

The **Random Timed Spawner** component spawns a dynamic slice that you specify. It drops that slice on a set interval — with some random interval variation — at a random point inside a volume you define.

The **Random Timed Spawner** component needs these other components on the same entity:
+ **[Spawner](component-spawner.md)** component – Handles spawning the slice.
+ **[Box Shape](component-shapes.md)** or **[Cylinder Shape](component-shapes.md)** component – Marks out the volume of spots where entities may spawn.

Together they let you shape the random distribution that picks the random points within the volume.

For now, these random distribution types govern how entities land in random positions:
+ Normal distribution
+ Uniform Real distribution

The **Random Timed Spawner** component ships with the LmbrCentral gem. For more information, see [Add modular features and assets with Gems](gems-system-gems.md).

**Example**
Here a **Random Timed Spawner** component is set to the Uniform Real distribution type.

**Contents**
+ [Random Timed Spawner Properties](#component-random-timed-spawner-properties)
  + [Timing](#component-random-timed-spawner-timing)
+ [EBus Request Bus Interface](#component-random-timed-spawner-ebus-request)
  + [Enable](#random-timed-spawner-ebus-enabled)
  + [Disable](#random-timed-spawner-ebus-disable)
  + [Toggle](#random-spawner-component-ebus-toggle)
  + [IsEnabled](#random-timed-spawner-ebus-is-enabled)
  + [SetRandomDistribution](#random-timed-spawner-ebus-set-random-distribution)
  + [GetRandomDistribution](#random-timed-spawner-ebus-get-random-distribution)
  + [SetSpawnDelay](#random-timed-spawner-ebus-set-spawn-delay)
  + [GetSpawnDelay](#random-timed-spawner-ebus-get-spawn-delay)
  + [SetSpawnDelayVariation](#random-timed-spawner-ebus-set-spawn-delay-variation)
  + [GetSpawnDelayVariation](#random-timed-spawner-ebus-get-spawn-delay-variation)
  + [Notification Bus Example Script](#random-timed-spawner-notification-bus-example-script)

### Random Timed Spawner Properties

**Enabled**
Lets slices spawn with the parameters you set.
Default value: `True`

**Random Distribution**
Picks the random distribution type the **Random Timed Spawner** component uses when building random spawn positions.
Default value: Uniform Real
Valid values: Normal, Uniform Real

### Timing

**Spawn Delay**
The gap between spawns, in seconds.
With the **Enabled** parameter at `true`, a value of `2.0` means a spawn fires every two seconds once the **Random Timed Spawner** component is active.
Default value: `5.0`
Valid values: -∞ to ∞

**Spawn Delay Variation**
How much random variation gets folded into the spawn delay.
For instance, a value of `1.0` paired with a **Spawn Delay** of `2.0` puts the spawn-time range at (`2.0` +/– `1.0`), or between `1.0` and `3.0` seconds.
Default value: `0`
Valid values: -∞ to ∞

### EBus Request Bus Interface

Use this EBus to reach an entity that carries a **Random Timed Spawner** component. It's available both at game run time and while editing, and you can get at it from C++, Lua, and the **Script Canvas** editor.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### Enable

Begins random spawning.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### Disable

Halts random spawning.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### Toggle

Flips random spawning on or off.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### IsEnabled

Reports whether the **Random Timed Spawner** component is currently spawning entities.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### SetRandomDistribution

Chooses which random distribution decides where the **Random Timed Spawner** component drops the entities it spawns.

**Parameters**
Type: `AZ::RandomDistributionType`

**Return**
None

**Scriptable**
Yes

### GetRandomDistribution

Gives back the random distribution type for the **Random Timed Spawner** component.

**Note**
In Lua, the value comes back as a number:
`0` – Normal distribution
`1` – Uniform Real distribution

**Parameters**
None

**Return**
Type: `AZ::RandomDistributionType`

**Scriptable**
Yes

### SetSpawnDelay

Sets the gap between entity spawns, in seconds.

**Parameters**
Type: Double

**Return**
None

**Scriptable**
Yes

### GetSpawnDelay

Gives back the gap between entity spawns, in seconds.

**Parameters**
None

**Return**
Type: Double

**Scriptable**
Yes

### SetSpawnDelayVariation

Sets the random swing in spawn delay, in seconds.

The **Random Timed Spawner** component takes that value and computes a random amount it adds onto the **Spawn Delay** parameter.

For instance, a **SpawnDelayVariation** of `1.0` paired with a **Spawn Delay** of `2.0` puts the spawn-time range at (`2.0` +/– `1.0`), or between `1.0` and `3.0` seconds.

For more information, see [Timing](#component-random-timed-spawner-timing).

**Parameters**
Type: Double

**Return**
None

**Scriptable**
Yes

### GetSpawnDelayVariation

Gives back the random swing in spawn delay, in seconds.

**Parameters**
None

**Return**
Type: Double

**Scriptable**
Yes

### Notification Bus Example Script

```
function example:OnActivate()
    RandomTimedSpawnerComponentRequestBus.Event.SetSpawnDelay(self.entityId, 0.5)
    RandomTimedSpawnerComponentRequestBus.Event.SetSpawnDelayVariation(self.entityId, 0.03)
end
```

## River Request Bus Interface

### River Request Bus Interface

Two event bus (EBus) interfaces back the **River** component: `RiverRequestBus`, plus `RoadsandRiversGeometryRequestsBus`, which it has in common with the **Road** component.

Details on `RoadsandRiversGeometryRequestsBus` are in [RoadsAndRiversGeometryRequestsBus Interface](component-road.md#component-roadsandriversgeometryrequestsbus-ebus).

The request functions below, called through `RoadsAndRiversGeometryRequestsBus`, let you communicate with the other components in your game.

For more information, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| SetWaterVolumeDepth | Assigns the river's water volume depth in meters. | Float | None | Yes |
| GetWaterVolumeDepth | Reads back the river's water volume depth setting in meters. | None | Float | Yes |
| SetTileWidth | Assigns the river's tile width in meters. | Float | None | Yes |
| GetTileWidth | Reads back the river's tile width setting in meters. | None | Float | Yes |
| SetWaterCapFogAtVolumeDepth | Chooses whether fog gets capped at the river's depth. | Boolean | None | Yes |
| GetWaterCapFogAtVolumeDepth | Reads back whether the Cap at Depth fog parameter is on. | None | Boolean | Yes |
| SetWaterFogDensity | Assigns how dense the fog in the water is. | Float | None | Yes |
| GetWaterFogDensity | Reads back the density setting of the fog in the water. | None | Float | Yes |
| SetFogColor | Assigns the color of the fog in the water. | AZ::Color | None | Yes |
| GetFogColor | Reads back the color setting of the fog in the water. | None | AZ::Color | Yes |
| SetFogColorAffectedBySun | Chooses whether the sun tints the fog color. | Boolean | None | Yes |
| GetFogColorAffectedBySun | Reads back whether the Affected by Sun fog parameter is on. | None | Boolean | Yes |
| SetWaterFogShadowing | Assigns how dark shadows are on the river's surface. | Float | None | Yes |
| GetWaterFogShadowing | Reads back the shadow-darkness setting on the river's surface. | None | Float | Yes |
| SetWaterCaustics | Chooses whether caustics are turned on. | Boolean | None | Yes |
| GetWaterCaustics | Reads back whether the caustic setting is on. | None | Boolean | Yes |
| SetWaterCausticIntensity | Assigns the strength of normals while caustics are generated. | Float | None | Yes |
| GetWaterCausticIntensity | Reads back the caustic Intensity parameter setting. | None | Float | Yes |
| SetWaterCausticHeight | Assigns how far above the water surface caustics stay visible. | Float | None | Yes |
| GetWaterCausticHeight | Reads back how far above the water surface caustics stay visible. | None | Float | Yes |
| SetWaterCausticTiling | Assigns how normals tile while caustics are generated. | Float | None | Yes |
| GetWaterCausticTiling | Reads back how normals tile while caustics are generated. | None | Float | Yes |
| SetPhysicalize | Chooses whether Physics is on (binding the river to CryPhysics). | Boolean | None | Yes |
| GetPhysicalize | Reads back whether Physics is enabled. | None | Boolean | Yes |
| SetWaterStreamSpeed | Assigns the speed at which physicalized objects drift along the river. Negative values push objects the other way. | Float | None | Yes |
| GetWaterStreamSpeed | Reads back the speed at which physicalized objects drift along the river. | None | Float | Yes |

## Script Canvas

### Script Canvas

Use the **Script Canvas** component to attach a script to an entity.

### Script Canvas Component Properties

These are the properties on the **Script Canvas** component:

**Script Canvas Asset**
Choose the script file you want the component to use.

## Simple State

### Simple State

The **Simple State** component delivers a basic state machine. A name plus zero or more entities stands for each state, and those entities switch on when the state is entered and switch off when it's left. The component can also sit in NullState, meaning no state is currently active.

![[Image NOT FOUND]]

### Simple State Component Properties

These are the properties on the **Simple State** component:

**Initial state**
Which state is active the first time the simple state component is activated.

**Reset on activate**
When selected, the simple state goes back to its configured initial state on activation rather than the state it held before it was deactivated.

**States**
The set of states defined on this simple state component.

**State ([0], [1], [2], etc)**
Holds a name for the state along with the entities switched on when the state is entered and switched off when it's exited.

**Name**
This state's name. It identifies which state the SetState API should transition to.

**Entities**
The entities that this state references.

### EBus Request Bus Interface

Through the EBus interface, the request functions below let you communicate with the other components in your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### SetState

Switches the active state to the named one.

**Parameters**
`stateName`

### EBus Notification Bus Interface

Through the EBus interface, the notification functions below let you communicate with the other components in your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### OnStateChanged

Reports that the state moved from state `oldName` to state `newName`.

**Parameters**
`oldName`
`newName`

What follows is a sample script that uses the **Request Bus Interface**.

```
local simplestateexample =
{
    Properties =
    {
        TransitionInterval = 1.0,
        States = {"Houses", "Nope", "Lamps", "Tree", "HouseAndTree", "NoState"},
    }
}

function simplestateexample:OnActivate()

self.TransitionCountDown = self.Properties.TransitionInterval
    self.StateIdx = 0
    self.tickBusHandler = TickBus.Connect(self)
    self.stateChangedHandler = SimpleStateComponentNotificationBus.Connect(self, self.entityId)

Debug.Log("SimpleStateComponent activated for entity: " .. tostring(self.entityId.id))
end

function simplestateexample:OnDeactivate()
    self.tickBusHandler:Disconnect()
    self.stateChangedHandler:Disconnect()
end

function simplestateexample:OnTick(deltaTime, timePoint)
    self.TransitionCountDown = self.TransitionCountDown - deltaTime
    if (self.TransitionCountDown < 0.0) then
        SimpleStateComponentRequestBus.Event.SetState(self.entityId, self.Properties.States[self.StateIdx + 1])
        self.StateIdx = (self.StateIdx + 1) % table.getn(self.Properties.States)
        self.TransitionCountDown = self.Properties.TransitionInterval
    end
end

function simplestateexample:OnStateChanged(oldState, newState)
    Debug.Log("Old State: " .. (oldState or "NullState")  .. " => New State: " .. (newState or "NullState"))
end

return simplestateexample
```

## Detaching Entities and Slice Instances

### Detaching Entities and Slice Instances

You can detach individual entities inside a slice, or you can detach the whole slice instance.
+ Once an entity is detached, it stops inheriting any changes from its source slice. Use this when you want the entity to stand on its own.
+ Once a slice instance is detached, none of the entities in its hierarchy inherit changes from the old source slice any longer. Use this when you want a slice instance, together with every child slice it contains, to become standalone entities.
+ This choice shows up only while you're working with the slice hierarchy of a slice instance.

![[Detach the selected entities or all entities in the slice instance.]]

**To detach specific entities within a slice instance**

1. From the **Entity Outliner**, select one or more entities that belong to a slice instance.

1. Right-click your selection and choose **Detach**, **Selection**.

A dialog box warns you that the entity will turn into a non-slice entity and that the action can't be undone.

1. Choose **Detach**. The selected entities now stand alone.

The whole slice instance can also be detached so that every entity in it stands alone.

**To detach a slice instance**

1. From the **Entity Outliner**, select any part of a slice.

1. Right-click your selection and choose **Detach**, **Instance**.

A dialog box warns you that the detached instance will stop inheriting any changes from its slice and that all of the slice instance's entities will turn into non-slice entities.

1. Choose **Detach**. Every entity now stands alone.

## Reverting and Forcing Overrides

### Reverting and Forcing Overrides

Altering any part of a slice instance — adding a component, removing one, or changing a component property — produces an override. Property overrides stand out in the **Entity Inspector** as bold orange text. Reverting an override clears it so the property goes back to inheriting from the source slice.

**To revert property overrides**

1. In the **Entity Inspector**, right-click the property, component, or entity you changed.

1. Choose **Revert overrides**, then pick one of these:
   + **Property** – Reverts the change to the property you picked.
   + **Component** – Reverts every change to the component you picked.
   + **Entity** – Reverts every change to the entity you picked, including added or removed components and changed properties.
![[Image NOT FOUND]]

### 

**Note**
In the **Entity Inspector**, reverting a parent entity's overrides leaves its children's overrides intact. Only the changes you made directly to the parent entity are affected.
If you instead revert the parent entity's overrides in the **Entity Outliner**, that also reverts its children's overrides.

### 

### Forcing a Property Override

Properties you haven't modified pick up changes from the source slice. To keep a property from inheriting those changes, force an override on it.

**To force a property override**

1. In the **Entity Inspector**, right-click a component property you haven't changed.

1. Choose **Force property override**.
![[Override changes for a property on a component.]]

The property override turns orange to show it no longer picks up changes from the slice.
