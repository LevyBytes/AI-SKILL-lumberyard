# Audio Trigger, Defining And Using Component Services, Particle, Physx Shape Collider

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Audio Trigger; Defining and Using Component Services; Particle; PhysX Shape Collider.

## Audio Trigger

### Audio Trigger

The **Audio Trigger** component delivers basic play and stop features, letting you wire up [Audio Translation Layer (ATL)](audio-default-controls.md) play and stop triggers that fire on demand. With an audio trigger you can also let the player start or stop audio triggers on entities by name.

### Audio Trigger Properties

The Audio Trigger component has the following properties.

**Default 'play' Trigger**
Type the name of the audio trigger this component fires when **'play'** is called. Change this property to point at a different default audio trigger.

**Default 'stop' Trigger**
Type the name of the audio trigger this component fires when **'stop'** is called. Any trigger works here; a **'stop'** trigger isn't required to stop audio, but pairing the two is good practice. Leave this blank and the **'stop'** trigger simply ends whatever audio trigger you set for **'play'**.

**Obstruction Type**
Pick an option for the raycasts used to calculate obstruction and occlusion.
+ **Ignore**
+ **SingleRay**
+ **MultiRay**

**Play immediately**
Tick this option to fire the audio **'play'** trigger as soon as the component activates.

### EBus Request Bus Interface

Use the following request functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### Play

Runs the default **'play'** trigger, if set.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### Stop

Runs the default **'stop'** trigger, if set. If no **'stop'** trigger is set, ends the default **'play'** trigger.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### ExecuteTrigger

Runs the specified audio trigger.

**Parameters**
`triggerName` – Name of the audio trigger to run.

**Return**
None

**Scriptable**
Yes

### KillTrigger

Cancels the specified audio trigger.

**Parameters**
`triggerName` – Name of the audio trigger to cancel.

**Return**
None

**Scriptable**
Yes

### KillTrigger

Cancels all audio triggers that are active on an entity.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### SetMovesWithEntity

Specifies whether triggers should update position as the entity moves.

**Parameters**
`shouldTrackEntity` – Boolean indicating whether triggers should track the entity's position.

**Return**
None

**Scriptable**
Yes

### EBus Response Bus Interface

Use the following response functions with the EBus interface to communicate with other components of your game.

For more information about using the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### OnTriggerFinished

Informs all listeners about an audio trigger that has finished playing (the sound has ended).

**Parameters**
`triggerId` – ID of trigger that was successfully executed.

**Return**
None

**Scriptable**
Yes

## Defining and Using Component Services

### Defining and Using Component Services

A component may, if it chooses, declare the services it provides, conflicts with, depends on, or requires. This service declaration is how you express the relationships between components when you author one. The component entity system reads that list to decide when components are conditionally added or removed, both at edit time and at run time. The declaration also fixes the order in which an entity's components are activated. In particular, any component supplying a service that another component depends on is activated ahead of it.

A sample service declaration is shown below.

```
static void GetProvidedServices(AZ::ComponentDescriptor::DependencyArrayType& provided)
{
      provided.push_back(AZ_CRC("ProvidedService"));
      provided.push_back(AZ_CRC("AnotherProvidedService"));
}

static void GetRequiredServices(AZ::ComponentDescriptor::DependencyArrayType& required)
{
      required.push_back(AZ_CRC("RequiredService"));
      required.push_back(AZ_CRC("AnotherRequiredService"));
}

static void GetIncompatibleServices(AZ::ComponentDescriptor::DependencyArrayType& incompatible)
{
      incompatible.push_back(AZ_CRC("IncompatibleService"));
}

static void GetDependentServices(AZ::ComponentDescriptor::DependencyArrayType& dependent)
{
      dependent.push_back(AZ_CRC("DependentOnService"));
}
```

**ProvidedService** – Names a service the component makes available. A `TransformComponent`, for example, might offer a `TransformService` that in turn supplies location data.

**RequiredService** – Names a service the component must have. Whatever components supply those required services are guaranteed to be present and active ahead of this component's activation. An audio component, say, may need to know its position and so require a `TransformService`. Because of that, the audio component can only go onto entities that already carry the component supplying `TransformService`.

**DependentService** – Names a service the component leans on but does not strictly require. The component entity system makes sure that components providing dependent services activate before the component itself does. For instance, an audio component might depend on the `physics` component. Where the entity has physics, the audio component can ask the `physics` component for physical material data. Even so, the audio component does not insist that physics be present.

**IncompatibleService** – Names a service that cannot coexist with the component. Consider these examples:
+ An entity is allowed only a single type of collider. So the `PrimitiveColliderService` declares the `MeshColliderService` as incompatible with it, and the reverse holds too.
+ You get the same result if two collider components each provide the `ColliderService` themselves and therefore declare `ColliderService` incompatible. Flagging a component as incompatible with `ColliderService` guarantees no other component carrying that same service joins the entity.
+ A common use of the `IncompatibleService` declaration is to enforce that an entity cannot hold more than one of the same component.

## Particle

### Particle

To drop a single particle emitter onto an entity, use the **Particle** component. A single entity can hold several **Particle** components.

### Particle Component Properties

![[Particle component properties]]

These are the properties exposed by the **Particle** component:

****

| Name | Description |
| --- | --- |
| Visible | When on, draws the emitter. |
| Enable | When on, switches the particle effect on. |
| Particle effect library | Names the particle effect library to use. The **Particle** component pulls its effects out of an XML file. |
| Emitters | Once a particle effect library is named, choose an emitter from the list. Should none be listed, build them in the [**Particle Editor**](particle-editor.md). |
| Color tint | Tint the effect by picking a color from the swatch. |
| Pre-Roll | When on, the emitter acts as if it had already been running forever. |
| Count scale | Scales the particle count. Valid values: `0` to `1000` Default value: `1` |
| Time scale | Scales how fast the emitter's time advances. Valid values: `0` to `1000` Default value: `1` |
| Pulse period | Sets how often the emitter restarts.  Default value: `1` |
| Global size scale | Scales every effect size at once. Valid values: `1` to `100` Default value: `1` |
| Particle size scale x | Scales particle size along the x-axis. Valid values: `1` to `100` |
| Particle size scale y | Scales particle size along the y-axis. Valid values: `1` to `100` |
| **Particle size scale z** | Scales particle size along the z-axis. Only geometry particles are affected. See the [Geometry](particle-editor-reference-particles.md#geometry-attribute) parameter for more. Valid values: `1` to `100` |
| Particle size scale random | Adds randomness to the particle size scale. Valid values: `0` to `1` |
| Speed scale | Scales the speed at which particles are emitted. Valid values: `1` to `1000` |
| Strength Curve Time | Drives all **Strength Over Emitter Life** curves. Rather than the real emitter lifetime, those curves read this **Strength Curve Time** parameter. Anything negative is disregarded. Valid values: `-1` to `1` |
| Ignore rotation | When on, disregards the entity's rotation. |
| Not attached | When on, disregards the entity's position, so the emitter stops tracking its entity. |
| Register by bounding box | When on, relies on the bounding box rather than the entity's position to show up in the visible area. |
| Use LOD | When off, disregards the emitter's level of detail ([LOD]). |
| Target Entity | Points emitters that have **Target Attraction** or similar features on at the chosen target entity. See [Movement Attribute](particle-editor-reference-movement.md) for more. |
| View distance multiplier | Tunes the farthest view distance. A value of `1` keeps the default, while `1.1` pushes it 10% past the default.  Use `100` for unlimited visibility. Valid values: `0` to `100` |
| Use VisAreas | Lets visible areas govern whether this component shows. |
| Enable audio | When on, switches audio on. |
| Audio RTPC | Choose the audio [Real-Time Parameter Control (RTPC)](audio-default-controls.md) that this particle effect instance drives. |

### EBus Request Bus Interface

To talk to the other components in your game, call the request function below over the EBus (event bus) interface.

For more details, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| Hide | Hides the emitter. | None | None | Yes |
| Show | Shows the emitter. | None | None | Yes |
| SetVisibility | Sets an explicit value for emitter visibility. | Boolean | None | Yes |

**Example**
The script below works through the EBus interface.

```
function example:OnActivate()
    ParticleComponentRequestBus.Event.Show(self.entityId)
    ParticleComponentRequestBus.Event.Hide(self.entityId)
    ParticleComponentRequestBus.Event.SetVisibility(self.entityId, false)
end
```

## PhysX Shape Collider

### PhysX Shape Collider

Drawing on the shape definition that a **Shape** component supplies, the **PhysX Shape Collider** component builds NVIDIA PhysX simulation collider geometry. These Shape components work with the PhysX Shape Collider:
+  [Box](component-shapes.md#box-shape-component-properties)
+  [Capsule](component-shapes.md#capsule-shape-component-properties)
+  [Polygon Prism](component-polygon-prism.md)
+  [Sphere](component-shapes.md#sphere-shape-component-properties)

**Note**
When the **PhysX Shape Collider** component sits on an entity alongside a supported Shape component, it yields a static (non-moving) entity. Making the entity dynamic (moving) also requires a [PhysX Rigid Body](component-physx-rigid-body-physics.md) component.

The PhysX Shape Collider resembles the [PhysX Collider](component-physx-collider.md) component, but here are cases where you'd pick it instead:
+  Code or script elsewhere relies on the Shape component's shape data. Say the shape also bounds another volume, like an audio or fog volume, and you want the collider geometry and that volume to stay in sync.
+  You want a Shape component, such as [Polygon Prism Shape](component-polygon-prism.md), that PhysX Collider doesn't offer.
+  You already have Shape components and would rather not migrate them onto PhysX Collider components.

Compared with the PhysX Collider component, the PhysX Shape Collider component carries a few limits:
+  Each entity supports just one Shape component and therefore only one PhysX Shape Collider component. You can still place any number of PhysX Collider components on that same entity, though.
+  You can't offset the PhysX Shape Collider component's position and rotation away from the entity position.

Using the PhysX Shape Collider component means turning on the [PhysX](gems-system-gem-physx.md) gem in your project.

For more information, see [Simulating physics behavior with the PhysX system](physx-intro.md).

**Topics**
+ [PhysX Shape Collider properties](#component-physx-shape-collider-properties)
+ [Complex polygon prism shapes](#complex-polygon-prism-shapes)
+ [Colliders as triggers](#colliders-as-triggers)

### PhysX Shape Collider properties

![[PhysX Shape Collider component interface.]]

****Collision Layer****
The collision layer given to this shape collider. See [Collision Layers](physx-configuration-collision-layers.md) for details.

****Collides With****
The collision group whose layers this shape collider will collide with. See [Collision Groups](physx-configuration-collision-groups.md) for details.

****Trigger****
With this on, the shape collider acts as a trigger. Rather than applying forces or reporting contact-point data, a trigger runs a fast overlap check only. Reach for this where a plain overlap between colliders does the job and you want to lighten PhysX computation.
Trigger Area components are legacy and can't be paired with PhysX Shape Collider.

****Simulated****
With this on, the shape collider participates in the physics simulation.

****In Scene Queries****
With this on, raycasts, shapecasts, and overlap can query this shape collider.

****Physics Material - Library****
Picks the physics material library used by this shape collider.

****Physics Material - Mesh Surfaces****
Selects a material from the physics material library for this shape collider.

****Tag****
Applies a tag to this shape collider. Tags give script or code a fast way to identify components.

****Rest offset****
The total of two PhysX bodies' rest offset values is the gap at which they settle. **Rest offset** has to be smaller than **Contact offset**. Valid values rage from **-Infinity** to **50**.

****Contact offset****
Two PhysX bodies start generating contacts once they fall within the sum of their contact offset values. **Contact offset** has to be larger than **Rest offset**. Valid values rage from **0** to **50**.

****Draw collider****
Draws this shape collider in the viewport. On by default.

### Complex polygon prism shapes

The [Polygon Prism Shape](component-polygon-prism.md) gets split automatically into convex pieces, so polygon prisms can serve as dynamic rigid bodies or as triggers in PhysX. That split refreshes on its own whenever you edit the polygon prism's vertices.

![[A complex polygon prism can't be converted to convex geometry.]]

Edit the vertices until the polygon prism stops being a simple polygon — for example, until it self-intersects — and the prism can no longer be carved into convex pieces. The Editor Console then shows an error, like the one below.

![[A complex polygon prism console error.]]

### Colliders as triggers

Triggers let colliders run efficient overlap tests. A collider tagged as a trigger has no forces applied when it intersects another collider. That comes in handy for noticing when something enters a region or when two objects overlap. Detect the overlap through Lua or Script Canvas.

**Note**
Since triggers skip contact resolution, you won't get the contact points between a trigger and another collider.
Trigger Area components are legacy and can't be paired with PhysX Shape Collider.
