# Physx Ragdoll, Physx Rigid Body, Point Light, Projector Light ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: PhysX Ragdoll; PhysX Rigid Body; Point Light; Projector Light; Rain.

## PhysX Ragdoll

### PhysX Ragdoll

The **PhysX Ragdoll** component lets you give a character in the animation system a physical body and drive behaviors such as hit reactions and death. That body is a tree of rigid bodies with simple shapes joined together. Tune the ragdoll's settings however you need for believable physics and good performance.

The **PhysX Ragdoll** component depends on the [PhysX Characters](gems-system-gem-physx-characters.md) gem.

For more on the PhysX system, see [Simulating physics behavior with the PhysX system](physx-intro.md).

### Using the PhysX Ragdoll Component

Building a ragdoll relies on the PhysX system together with the **Animation Editor**.

**To use the PhysX Ragdoll component**

1. From Lumberyard Editor, attach the **PhysX Ragdoll** component to an entity that stands in for a character. See [Adding Components to an Entity](component-working-adding.md) for details.

1. Choose **Tools**, **Animation Editor**.

1. With the **Animation Editor**, build and steer the ragdoll's physical body. See [Creating and Simulating a PhysX Ragdoll](animation-editor-creating-and-simulating-physx-ragdoll.md) for details.

### PhysX Ragdoll Component Properties

![[PhysX Ragdoll component properties.]]

| Property | Description |
| --- | --- |
| Position Iteration Count | How many iterations go toward joint stability and accuracy.  A higher count looks more realistic but costs performance.  A lower count can misbehave, with joints coming apart and ragdoll pieces sinking into the terrain. Default: `16` Valid values: `1` to `255` |
| Velocity Iteration Count | How many iterations go toward sorting out collisions — things like rigid body intersection and restitution (bounciness).  A higher count resolves collisions per the material settings but costs performance.  Lower the count to cut your ragdoll's restitution. Default: `8` Valid values: `1` to `255` |
| Enable Joint Projection | When set, joint projection holds joint constraints together under stress, like ragdoll pieces flailing around. It can make things look more plausible. On by default. |
| Joint Projection Linear Tolerance | The largest linear deviation PhysX permits per joint. Going below `0.001` meters tends to cause jitter, so it's discouraged.  Editing this requires the **Enable Joint Projection** property to be set. Default: `0.001` |
| Joint Projection Angular Tolerance | The largest angular deviation PhysX permits per joint. Going below `1` degree tends to cause jitter, so it's discouraged.  Editing this requires the **Enable Joint Projection** property to be set. Default: `1` |

## PhysX Rigid Body

### PhysX Rigid Body

The **PhysX Rigid Body** component turns the entity into a solid rigid object that can move and collide with other PhysX entities. For instance, drop the **PhysX Rigid Body** component onto an entity to make a projectile.

A **PhysX Rigid Body** component runs in one of two main modes.

**Dynamic**
Lumberyard simulates dynamic rigid bodies in full and has them react to collisions with other rigid bodies. When two dynamic objects collide, Lumberyard applies forces for a believable physics result. Gravity is applied to dynamic-mode rigid bodies as well, though you can switch that off per rigid body on the component. Reach for dynamic rigid bodies on semi-realistic solid objects governed by gravity and other forces.
Dynamic is the default.

**Kinematic**
Kinematic rigid bodies aren't fully simulated. Script moves them, and forces and gravity leave them alone. Movement comes from the `SetKinematicTarget` method you call in script.
Reach for this with objects like moving platforms, doors, or anything that doesn't need full physics simulation.

**Note**
Always put the **PhysX Rigid Body** component at the top of an entity hierarchy. Placing it on a child entity can clash with the entity's world transform and produce undefined behavior.

The **PhysX Rigid Body** components requires the [PhysX](gems-system-gem-physx.md) gem.

For more information, see [Simulating physics behavior with the PhysX system](physx-intro.md).

**Topics**
+ [PhysX Rigid Body component properties](#component-physx-rigid-body-physics-properties)
+ [Creating a Dynamic PhysX Entity](#example-creating-dynamic-game-entity)

### PhysX Rigid Body component properties

![[PhysX Rigid Body component properties.]]

These are the properties on the **PhysX Rigid Body** component.

**Initial linear velocity**
Sets the rigid body's starting linear velocity at spawn, producing motion along that velocity's direction.

**Initial angular velocity**
Sets the rigid body's starting angular velocity at spawn, producing rotation along that velocity's direction.

**Linear damping**
Sets how fast linear velocity decays over time even with no forces on the rigid body. A non-zero value will eventually halt the rigid body when no linear force is applied.
The value has to be non-negative, between **0** and **infinity**.

**Angular damping**
Sets how fast angular velocity decays over time even with no forces on the rigid body. A non-zero value will eventually halt the rigid body when no torque force is applied.
The value has to be non-negative, between **0** and **infinity**.

**Sleep threshold**
Sets the kinetic energy per unit mass under which the rigid body may go to sleep.
The value has to be non-negative, between **0** and **infinity**.

**Start asleep**
With this on, the rigid body component spawns asleep and wakes once a strong enough force is applied.

**Interpolate motion**
With this on, the motion produced by the simulation is smoothed.
Turn it on for objects needing smooth motion, like vehicles.

**Gravity enabled**
With this on, gravity acts on the rigid body. This only matters for dynamic rigid bodies.

**Kinematic**
With this on, the rigid body is kinematic. Gravity and other forces leave it alone, and script moves it instead.
With this off, the rigid body is dynamic. It reacts to gravity and other forces, and PhysX simulates its motion.

**CCD enabled**
With this on, the rigid body uses continuous collision detection (CCD). It helps fast-moving objects keep collision detection accurate. Turning continuous collision detection on exposes two more properties, **Min advance coefficient** and **CCD Friction**.
To use this property, you also have to set **Continuous Collision Detection** in the **PhysX Configuration** window. See [World Configuration](physx-configuration-global.md#physx-configuration-global-world).

**Min advance coefficient**
Smaller values curb clipping but can hurt motion smoothness.
The value has to be a decimal between **0.01** and **0.99**.

**CCD friction**
With this on, friction kicks in while CCD collisions are resolved.

**Compute mass**
With this on, the rigid body's mass is computed.

**Mass**
With **Compute Mass** off, you can set a **Mass** value for the PhysX rigid body. Valid **Mass** values range for **0** to **Infinity**.

**Compute COM**
With this on, the rigid body's center of mass is computed.

**COM offset**
With **Compute COM** off, you can give the center of mass as an offset.

**Compute inertia**
With this on, inertia is computed from the rigid body's mass and shape.

**Inertia diagonal**
With **Compute inertia** off, the **Inertia diagonal** you supply becomes the inertia tensor's diagonal entries.

**Maximum angular velocity**
Angular velocity gets clamped to the value you set. Valid values range from **0** to **infinity**.

**Include non-simulated shapes in Mass**
With this on, non-simulated shapes count toward the mass, center of mass, and inertia calculations.

**Debug draw COM**
With this on, the center of mass is shown for this PhysX rigid body.

### Creating a Dynamic PhysX Entity

When a PhysX entity is dynamic, it's free to move around and bump into other entities.

**To create a dynamic PhysX entity**

1. Create an entity. See [Creating an Entity](creating-entity.md) for details.

1. From the **Entity Inspector**, choose **Add Component** and pick a **[Mesh](component-static-mesh.md)** component.

1. For **Mesh asset**, choose the mesh asset that makes your entity visible, such as a `box.cgf`.

1. Attach the **PhysX Collider** component to the entity.

1. Attach the **PhysX Rigid Body** component to the entity.

1. Build a second entity to serve as your PhysX terrain. See the **[PhysX Terrain](component-physx-terrain.md)** component for details.

1. Press **Ctrl+G** to enter gameplay mode.
**Example**

This entity carries a **PhysX Collider** component and a **PhysX Rigid Body** component. Being dynamic, the object drops and then strikes the **PhysX Terrain** component.
![[Animated example of a dynamic entity falling to the terrain and bouncing around.]]
**Note**
On the **[Transform](component-transform.md)** component, clear the **Static** property. That keeps the mesh moving along with the physics simulation.

## Point Light

### Point Light

Put the **Point Light** component on an entity to make a point of light.

These are the settings on the **Point Light** component:

**Visible**
Reveals the light.

**On initially**
Sets whether the light is on at creation.

### General Settings

Here are the general settings:

**Color**
The light's color.
Default value: 0xFFFFFFFF

**Diffuse multiplier**
Drives how strong the diffuse color is.
Default value: 1

**Specular multiplier**
Drives how strong the specular brightness is.
Default value: 1

**Ambient**
The light serves as a multiplier on cubemap values.

### Point Light Settings

Here are the point light settings:

**Max Distance**
The farthest radius at which this light can be seen.
Default value: 2

**Attenuation bulb size**
The radius, in meters, before light falloff sets in.
Default value: 0

### Options

Here are the options:

**View distance multiplier**
Tunes the maximum view distance. For instance, **1.0** keeps the default and **1.1** reaches 10% beyond it.
Default value: 1

**Minimum spec**
The lowest specification value at which this light turns on.
Default value: Low

**Cast shadow spec**
The lowest specification at which shadows are cast.
Default value: Never

**Voxel GI mode**
How the light works with voxel global illumination (GI). Choose **None**, **Static**, or **Dynamic**.

**Use VisAreas**
Visible areas affect the light. Leave it off and the light pays no attention to visible areas.

**Indoor only**
The light renders indoors only.

**Affects this area only**
The light reaches only its immediate area.

**Volumetric fog only**
The light touches volumetric fog only.

**Volumetric fog**
The light touches volumetric fog plus the area around it.

### Shadow Settings

Here are the shadow settings:

**Terrain Shadows**
Counts the terrain among this light's shadow casters.

### Animation

Here are the animation settings:

**Style**
Type a number to choose a preset light animation curve defined in the `Light.cfx` file, to be played. Valid values are **0** to **48**. Values **40** to **48** are also available for testing and debugging.
Default value: 0

**Speed**
A multiple of the base animation rate. For instance, **2.0** runs an animation at double speed.
Default value: 1

**Phase**
The animation's start offset, from **0** to **1**. **0.1** lands 10% into the animation. You might use this, for example, to keep lights that share a scene and animation from playing in lockstep.
Default value: 0

### EBus Request Bus Interface

Talk to other components in your game with these request functions on the EBus interface.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

Every light component shares a common set of EBus functions. For more information, see [Light Components EBus Request Bus Interface](component-area-light.md#component-light-ebusrequest).

## Projector Light

### Projector Light

Put the **Projector Light** component on an entity to cast a projected light.

These are the settings on the **Projector Light** component:

**Visible**
Reveals the light.

**On initially**
Sets whether the light is on at creation.

### General Settings

Here are the general settings:

**Color**
The light's color.
Default value: 0xFFFFFFFF

**Diffuse multiplier**
Drives how strong the diffuse color is.
Default value: 1

**Specular multiplier**
Drives how strong the specular brightness is.
Default value: 1

**Ambient**
When selected, the light serves as a multiplier on cubemap values.

### Project Light Settings

Here are the point light settings:

**Max Distance**
How far the projector light reaches, in meters.
Default value: 5

**Attenuation bulb size**
The radius, in meters, before light starts to fade.
Default value: 0

**FOV**
The projector light's field of view (FOV), in degrees.
Default value: 90

**Near plane**
The near plane's distance from the projector light, in meters. Objects sitting behind this plane go untouched by the projector light.

**Texture**
The projector light's texture file. With no texture, no light shines.

**Material**
The projector light's material file.

### Options

Here are the options:

**View distance multiplier**
Tunes the maximum view distance. For instance, **1.0** keeps the default and **1.1** reaches 10% beyond it.
Default value: 1

**Minimum spec**
The lowest specification value at which this light turns on.
Default value: Low

**Cast shadow spec**
The lowest specification at which shadows are cast.
Default value: Never

**Voxel GI mode**
How the light works with voxel global illumination (GI). Choose **None**, **Static**, or **Dynamic**.

**Use VisAreas**
Visible areas affect the light. Leave it off and the light pays no attention to visible areas.

**Indoor only**
The light renders indoors only.

**Affects this area only**
The light reaches only its immediate area.

**Volumetric fog only**
The light touches volumetric fog only.

**Volumetric fog**
The light touches volumetric fog plus the area around it.

### Shadow Settings

Here are the shadow settings:

**Terrain Shadows**
Counts the terrain among this light's shadow casters.

### Animation

Here are the animation settings:

**Style**
Type a number to choose a preset light animation curve defined in the `Light.cfx` file, to be played. Valid values are **0** to **48**. Values **40** to **48** are also available for testing and debugging.
Default value: 0

**Speed**
A multiple of the base animation rate. For instance, **2.0** makes an animation play at double speed.
Default value: 1

**Phase**
The animation's start offset, from **0** to **1**. **0.1** lands 10% into the animation.
You might use this, for example, to keep lights that share a scene and animation from playing in lockstep.
Default value: 0

### Additional Resources
+ For more on the **Projector Light** component, see the following:
  + [Intro to Environment Lighting]
  + [Getting Started: Using Lighting Tutorial (video)]

### EBus Request Bus Interface

Talk to other components in your game with these request functions on the EBus interface.

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

Every light component shares a common set of EBus functions. For more information, see [Light Components EBus Request Bus Interface](component-area-light.md#component-light-ebusrequest).

## Rain

### Rain

****

| --- |
| This feature is in [preview] release and is subject to change.  |

Reach for the **Rain** component to add rain, puddles, and ripples across the terrain. A level can hold several **Rain** components, yet only one is ever active; whichever **Rain** component switched on most recently wins, and Lumberyard renders that one.

Switching on the **Rain** component means enabling the Rain gem first. For more information, see [Rain Gem](gems-system-gem-rain.md).

![[Add the Rain component to your entity to enable rain effects in your level.]]

**Note**
With both a **[Snow](component-snow.md)** and a **Rain** component in your level, whichever switched on last wins; you can't run **Snow** and **Rain** together.

**Contents**
+ [Turning Rain On or Off](#component-rain-enabling-disabling)
+ [Editing Rain Effects](#component-rain-editing)
+ [Rain Component Properties](#component-rain-properties)
+ [EBus Request Bus Interface](#component-rain-ebus-request)
  + [Request Bus Example Script](#rain-ebus-example-script)

### Turning Rain On or Off

In Lumberyard Editor you switch rain on or off by toggling **AI/Physics** or by starting and stopping the game.

**To toggle rain effects on or off in Lumberyard Editor**
+ Do one of the following:
  + Down in the viewport's bottom-right corner, click **AI/Physics**.
  + Choose **Game**, **Enable Physics/AI**.
  + Press **Ctrl+P**.
  + Hit **Ctrl+G** for gameplay mode, then **Esc** to halt the game.

### Editing Rain Effects

Rain effects can only be edited while the **AI/Physics** toggle is off.

**To edit rain effects**

1. Turn off **AI/Physics**.

1. Adjust whichever **Rain** component properties you like.

1. Turn **AI/Physics** back on, and your edits appear in the viewport.

### Rain Component Properties

![[Rain component properties to customize the rain effects in your level.]]

These are the properties on the **Rain** component:

****

| Property | Description |
| --- | --- |
| Enabled | Sets whether rain effects run. Default value: `True` |
| **Use VisArea** | Sets whether rain shows up while the player stands inside a visible area.  For more information, see the **[VisArea](component-vis-area.md)** component. Default value: `False` |
| Disable Occlusion | Sets whether objects skip rainfall effects. Turning on the **Rain occluder** parameter in an object's **Mesh** component keeps rain from touching it.  For more information, see [Mesh Component: Advanced Options](component-static-mesh.md#static-mesh-properties-advanced). Default value: `False` |
| Radius | How wide the area is where puddles form. Rain still hits the screen past the set radius. Default value: `10000` Valid values: `0` to `10000` |
| Amount | How much rain and other effects the **Rain** component produces. Default value: `1` Valid values: `0` to `100` |
| Diffuse Darkening | How much darkening lands on the surfaces rain touches. Default value: `0.5` Valid values: `0` to `1` |
| The **Rain** component carries the following raindrop options. |  |
| Amount | How many raindrops there are. Default: `0.5` Valid values: `0` to `100` |
| Speed | How fast the raindrops fall. Default: `1.0` Valid values: `0` to `100` |
| Lighting | How bright the raindrops are. Default: `1.0` Valid values: `0` to `100` |
| The **Rain** component carries the following puddle options. |  |
| Amount | The depth and brightness of rain puddles. Default: `1.5` Valid values: `0` to `10` |
| Mask Amount | The strength of the puddle mask. At `1`, puddles of rain form among patches of land. Default: `1` Valid values: `0` to `1` |
| Ripple Amount | The strength and frequency of ripples in the rain puddles. Default: `2` Valid values: `0` to `100` |
| Splashes Amount | The strength and frequency of the splashes raindrops make. Default: `1.3` Valid values: `0` to `1000` |

### EBus Request Bus Interface

Talk to other components in your game with these request functions on the EBus interface. Use this EBus to reach an entity that carries a **Rain** component. It's available both at game run time and while editing, and you can get at it from C++, Lua, and the **Script Canvas** editor.

When set, the individual setters on this bus refresh the rain simulation right away. Changing several parameters this way can hurt performance. To dodge that, set many parameters in one shot with [GetRainOptions](#get-rain-options) and [SetRainOptions](#set-rain-options).

For more information , see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| Enable | Turns rain effects on. | None | None | Yes |
| Disable | Turns rain effects off. | None | None | Yes |
| Toggle | Flips rain effects on or off. | None | None | Yes |
| IsEnabled | Gives back `true` when rain effects are on. | None | Type: Boolean | Yes |
| SetIgnoreVisAreas | Sets whether rain effects skip visible areas. At `true`, rain shows even inside visible areas. At `false`, no rain renders in a visible area.  For more information, see the **[VisArea](component-vis-area.md)** component. | Type: Boolean | None | Yes |
| GetIgnoreVisAreas | Gives back `true` when rain effects skip visible areas. | None | Type: Boolean | Yes |
| SetDisableOcclusion | Sets whether rain effects reach objects flagged as occluders. Turning on the **Rain occluder** parameter in an object's **Mesh** component keeps rain from touching it. For more information, see [Mesh Component: Advanced Options](component-static-mesh.md#static-mesh-properties-advanced). At `true`, objects flagged as rain occluders get rain effects. At `false`, those objects skip rain effects. | Type: Boolean | None | Yes |
| GetDisableOcclusion | Gives back `true` when rain effects reach objects flagged as occluders. | None | Type: Boolean | Yes |
| SetRadius | Sets how wide rain effects span. The **Rain** component makes puddles only within the set radius, while raindrops always render across the level. | Type: Float | None | Yes |
| GetRadius | Gives back how wide rain effects span. | None | Type: Float | Yes |
| SetAmount | Sets the total amount of rain, puddles, and splashes. | Type: Float | None | Yes |
| GetAmount | Gives back the total amount of rain, puddles, and splashes. | None | Type: Float | Yes |
| SetDiffuseDarkening | Sets how much darkening lands on the surfaces rain touches. | Type: Float | None | Yes |
| GetDiffuseDarkening | Gives back how much darkening lands on the surfaces rain touches. | None | Type: Float | Yes |
| SetRainDropsAmount | Sets how many raindrops appear. | Type: Float | None | Yes |
| GetRainDropsAmount | Gives back how many raindrops appear. | None | Type: Float | Yes |
| SetRainDropsSpeed | Sets how fast raindrops fall. | Type: Float | None | Yes |
| GetRainDropsSpeed | Gives back how fast raindrops fall. | None | Type: Float | Yes |
| SetRainDropsLighting | Sets how bright the raindrops are. | Type: Float | None | Yes |
| GetRainDropsLighting | Gives back how bright the raindrops are. | None | Type: Float | Yes |
| SetPuddlesAmount | Sets the depth and brightness of the puddles. | Type: Float | None | Yes |
| GetPuddlesAmount | Gives back the depth and brightness of the puddles. | None | Type: Float | Yes |
| SetPuddlesMaskAmount | Sets how strong the puddle mask on the puddles is. | Type: Float | None | Yes |
| GetPuddlesMaskAmount | Gives back how strong the puddle mask on the puddles is. | None | Type: Float | Yes |
| SetPuddlesRippleAmount | Sets the strength and frequency of ripples in puddles. | Type: Float | None | Yes |
| GetPuddlesRippleAmount | Gives back the strength and frequency of ripples in puddles. | None | Type: Float | Yes |
| SetSplashesAmount | Sets how strong the splash effects the rain makes are. | Type: Float | None | Yes |
| GetSplashesAmount | Gives back how strong the splash effects the rain makes are. | None | SnowOptions | Yes |
| SetRainOptions | Sets every option on the **Rain** component. | RainOptions | None | Yes |
| GetRainOptions | Gives back a data structure holding every option on the **Rain** component. | None | RainOptions | Yes |
| UpdateRain | Points Lumberyard at this **Rain** component as the basis for rain effects. Whichever **Rain** component is invoked last wins, and Lumberyard uses it. | None | None | Yes |

### Request Bus Example Script

```
function example:OnActivate()
    RainComponentRequestBus.Event.SetAmount(self.entityId, 5.0)
    RainComponentRequestBus.Event.Toggle(self.entityId)
end
```
