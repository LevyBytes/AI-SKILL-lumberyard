# Blast Family Mesh Data Component, Decal, Infinite Ocean, Physx Collider

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Blast Family Mesh Data component; Decal; Infinite Ocean; PhysX Collider.

## Blast Family Mesh Data component

### Blast Family Mesh Data component

****

| --- |
| This feature is an [experimental] release and is subject to change.  |

The **Blast Family Mesh Data** component is where you assign the mesh and material assets for NVIDIA Blast entities. It pairs with the **Blast Family** component. This topic covers the **Blast Family Mesh Data** component's properties.

The [NVIDIA Blast gem](nvidia-blast.md) supplies the **Blast Family Mesh Data** component.

For guidance on putting the **Blast Family Mesh Data** component to use, see [Simulated destruction with NVIDIA Blast](nvidia-blast-intro.md).

### Blast Family Mesh Data component properties

**Show mesh assets**
When ticked, you can hand-add mesh assets to this **Blast Family Mesh Data** component.
Ticking **Show mesh assets** reveals the **Mesh assets** list. Click the **+** button to the right of **Mesh assets** to create a list entry. Click the **Folder** button to choose a mesh for that entry.

**Material**
The material providing the visual look of the meshes in this **Blast Family Mesh Data** component.

**Blast Slice**
A blast slice for this **Blast Family Mesh Data** component. Blast slices come out of processing blast assets with the Python asset builder for NVIDIA Blast. A blast slice automatically loads the mesh assets and material into the **Blast Family Mesh Data** component.

## Decal

### Decal

Reach for the **Decal** component when you want to drop a decal onto an entity.

### Decal Component Properties

These are the properties carried by the **Decal** component:

**Visible**
When checked, the decal is shown.

**Projection Type**
Chooses which way the decal projects: **Planar**, **On Terrain**, or **On Terrain and Static Objects**.
Default value: Planar

**Material**
Points to the decal's material file.

**Sort Priority**
Where this decal sorts against the other decals in the system.
Valid values: 0 – 255
Default value: 16

**Depth**
How deep deferred decals project.
Valid values: 0 – 10
Default value: 1

**Offset**
Lets you nudge the decal away from the entity's own position.
Default value: 0,0,0

**Opacity**
How transparent the decal appears (deferred decals only).

**Deferred**
Reads **No** for the **Planar** and **On Terrain Projection Type** options, and **Yes** for **On Terrain and Static Objects**.

**Max view distance**
The greatest range from which this decal stays visible.

**View distance multiplier**
Multiplies the fade-out camera distance that gets computed automatically.

**Minimum spec**
The lowest spec at which the decal stays active.

### EBus Request Bus Interface

Talk to the other components in your game through the EBus interface using the request function below.

For background on the event bus (EBus) interface, see Working with the Event Bus (EBus) system.

### SetVisibility

Forces the decal's visibility to a specific value (true/false).

**Parameters**
`true` or `false`

### Show

Shows the decal.

**Parameters**
None

### Hide

Hides the decal.

**Parameters**
None

Below is a sample script that uses the **Request Bus Interface**.

```
function decalexample:OnActivate()
    DecalComponentRequestBus.Event.Hide(self.entityId)
    DecalComponentRequestBus.Event.Show(self.entityId)
    DecalComponentRequestBus.Event.SetVisibility(self.entityId, false)
end
```

## Infinite Ocean

### Infinite Ocean

****

| --- |
| This feature is in [preview] release and is subject to change.  |

Adding an ocean surface to your level is what the **Infinite Ocean** component does. That ocean stretches all the way to the horizon, wherever the camera travels through the environment.
+ The ocean simulation rests on a fast Fourier transform (FFT) noise-based gradient, along with normal and height maps, and blends several frequencies and scales to make ambient waves.
+ Players are able to interact with the ocean waves and set off wave propagation, for instance by firing into the water.
+ On higher-end machines, vertex displacement comes into play and enables extra water interaction such as buoyancy and floating objects.

**Note**
Turning on the **Infinite Ocean** component requires that the Water gem be enabled. For details, see [Add modular features and assets with Gems](gems-system-gems.md).

**Example Infinite Ocean Component**

![Example Infinite Ocean component in Lumberyard.]

Rendering water in real time is involved, owing to the visual and physical factors at play. As one example, light behaves differently as it crosses from air into water. Although most sunlight bounces off the ocean, a sizable share also enters the water, which absorbs light more strongly than air does. Visible light is made up of a rainbow of differing wavelengths, which show up as different colors.

As an example, blue light reaches deeper into the water, lending the ocean its blue and green tones. The ocean, by contrast, soaks up the red, orange, and yellow wavelengths, stripping those colors out. When light meets a substance, it does one of the following:
+ The light strikes the substance's molecules and then scatters, bouncing off every which way.
+ The light travels straight through the substance.
+ The substance soaks up the light, whether completely or just at certain wavelengths. Lumberyard refers to this as *underwater fog*.

Within Lumberyard, a mix of elements such as sunlight, reflections, and environment probes all feed into how the ocean surface renders. Together those elements approximate how light scatters and gets absorbed within the ocean.

**Topics**
+ [Adding the Infinite Ocean Component](#adding-the-infinite-ocean-component)
+ [Understanding Water Properties](infinite-ocean-component-water-properties-examples.md)
+ [Infinite Ocean Component Properties](infinite-ocean-component-properties.md)
+ [Water Shader Material for the Infinite Ocean Component](infinite-ocean-component-water-shader-material.md)
+ [Best Practices Working with the Infinite Ocean Component](infinite-ocean-component-best-practices.md)
+ [Additional Workflow](infinite-ocean-component-additional-worklow.md)
+ [Console Variables for the Infinite Ocean Component](infinite-ocean-component-console-variables.md)
+ [Infinite Ocean Component with the Track View Editor](infinite-ocean-track-view-editor.md)
+ [Infinite Ocean Component Request Bus Interface](infinite-ocean-component-request-bus-interface.md)
+ [Using the Infinite Ocean Component with Script Canvas](infinite-ocean-component-working-with-script-canvas.md)

### Adding the Infinite Ocean Component

**To create an infinite ocean in your level**

1. [Create an entity](creating-entity.md) in your level.

1. Within the **Entity Inspector**, click **Add Component**, then pick the **Infinite Ocean** component.

For details, see [Working with Components](component-working.md).

## PhysX Collider

### PhysX Collider

Games and real-time applications push physics to resolve within a fraction of a second. To keep that simulation fast, the PhysX Collider component lets you describe collisions between entities using either primitive shapes or PhysX mesh assets. A basic entity like a crate may get by with one PhysX Collider component, whereas heavier objects such as vehicles can call for several.

**Note**
On its own, attaching the PhysX Collider component yields a static (non-moving) entity — think of a wall or a mountain. Making an entity dynamic (moving) additionally calls for a **[PhysX Rigid Body](component-physx-rigid-body-physics.md)** component. That **PhysX Rigid Body Physics** component needs either a primitive collider or a convex mesh collider. Static entities are the only place triangle mesh physics assets function.

Using the PhysX Collider component depends on having the [PhysX](gems-system-gem-physx.md) gem turned on in your project.

Further detail lives in [Simulating physics behavior with the PhysX system](physx-intro.md).

**Topics**
+ [PhysX Collider properties](#component-physx-collider-properties)
+ [Static PhysX entities](#static-physx-entities)
+ [Primitive colliders](#primitive-colliders)
+ [Physics asset colliders](#physics-asset-colliders)
+ [Collider component mode](#colliders-component-mode)
+ [Colliders as triggers](#colliders-as-triggers)

### PhysX Collider properties

![[PhysX Collider component interface.]]

****Collision Layer****
The collision layer given to this collider. See [Collision Layers](physx-configuration-collision-layers.md) for details.

****Collides With****
The collision group whose layers this collider will collide with. See [Collision Groups](physx-configuration-collision-groups.md) for details.

****Trigger****
Marks this collider as a trigger. Rather than applying forces or reporting contact-point data, a trigger runs a fast overlap check only. Reach for this where a plain overlap between colliders does the job and you want to lighten PhysX computation.
Triggers don't support triangle meshes.
You can't pair Trigger Area components with PhysX Collider.

****Simulated****
With this on, the shape collider participates in the physics simulation.

****In Scene Queries****
With this on, raycasts, shapecasts, and overlap can query this shape collider.

****Offset****
The collider's local offset position, measured relative to the entity.

****Rotation****
The collider's local rotation about the **Offset** of the PhysX collider component.

****Physics Material - Library****
Picks the physics material library used by this collider.

****Physics Material - Mesh Surfaces****
Selects a material from the physics material library for this collider. Multiple materials can be assigned to one collider. See [Physics materials](physx-materials.md) for details.

****Tag****
Applies a tag to this collider. Tags give script or code a fast way to identify components.

****Rest offset****
The total of two PhysX bodies' rest offset values is the gap at which they settle. **Rest offset** has to be smaller than **Contact offset**. Valid values rage from **-Infinity** to **50**.

****Contact offset****
Two PhysX bodies start generating contacts once they fall within the sum of their contact offset values. **Contact offset** has to be larger than **Rest offset**. Valid values rage from **0** to **50**.

****Shape****
The collider's shape, which can be a primitive shape or a physics asset.
For a primitive shape, pick **Box**, **Sphere**, or **Capsule**. See [Primitive colliders](#primitive-colliders) for details.
For a physics asset, pick **Physics Asset**. See [Physics asset colliders](#physics-asset-colliders) for details.

****PhysX Mesh** (Physics Asset shape)**
Attaches a physics asset to the collider. See [FBX Settings PhysX export](fbx-physx-export.md) for details.

![[PhysX Collider component interface, Sphere.]]

****Radius** (Sphere shape)**
A multiplier on the sphere collider's radius. The sphere primitive's size equals **Radius** times the largest entry in the **Scale** property of the **[Transform](component-transform.md)** component.

![[PhysX Collider component interface, Box.]]

**Dimensions** (Box shape)
The box collider's width, depth, and height.

![[PhysX Collider component interface, Capsule.]]

**Height** (Capsule shape)
The capsule primitive shape's height. A capsule's height property has to be at least double its radius property. As an example, a capsule with radius **5.0** has a minimum height of **10.0**.

**Radius** (Capsule shape)
The capsule primitive shape's radius. A capsule's radius property can't exceed half its height property. As an example, a capsule with height **10.0** has a maximum radius of **5.0**.

**Asset Scale**
Scales the collider shape on its own, apart from the entity.

**Physics Materials from Mesh**
With the **Physics Asset** shape chosen and **Physics Materials from Mesh** turned on, the mesh material's surface type drives the collider's physics material automatically. Should that surface type be absent from the **Physics Material - Library**, the **Physics Material - Mesh Surface** falls back to default. While this option is on, the collider **Mesh Surfaces** properties stay locked.

**Draw Collider**
Draws the collider in the viewport. On by default.

**Edit**
Turns on collider component mode so you can adjust the collider's properties in the viewport with manipulators.

### Static PhysX entities

A static PhysX entity stays put while still interacting with other entities.

**To create a static PhysX entity**

1. Create an entity. See [Creating an Entity](creating-entity.md) for details.

1. From the **Entity Inspector**, choose **Add Component** and pick the **[Mesh](component-static-mesh.md)** component.

1. On the **Mesh** component, set a mesh asset in the **Mesh asset** property.

1. Back in the **Entity Inspector**, choose **Add Component** and pick the **PhysX Collider** component.

1. On the **PhysX Collider** component, set **Shape** to **Box** and adjust the **Dimensions** property until the box wraps the mesh asset.

1. Hit **Control+G** to switch into play mode. Lacking a **PhysX Rigid Body** component, your entity stays static and won't move.
![[PhysX Collider component example entity that is static.]]
**Tip**
Turn on the **Static** property of the **[Transform](component-transform.md)** component. Doing so unlocks optimizations meant for static entities.

### Primitive colliders

Adding the **PhysX Collider** component to an entity lets you choose from these basic collider shapes.
+ **Sphere**
+ **Box**
+ **Capsule**

No underlying mesh backs these primitive shapes. Since dimensions rather than a mesh define them, they run fast and are worth using whenever you can.

### Physics asset colliders

Physics asset colliders come either from meshes authored in a modeling application or from convex meshes the FBX exporter generates automatically. Their added complexity over plain shapes makes them less efficient. Save physics asset colliders for situations needing collision detection that hugs the visible mesh's intricate form more closely. See [FBX Settings PhysX export](fbx-physx-export.md) to generate PhysX collider mesh assets for your project.

**Note**
To set up a mesh collider with varying properties:
Build the mesh collider in a third-party content creation tool, then run it through the FBX exporter to bring it into your project. A mesh collider made this way only attaches to static entities.
Otherwise, hang several **PhysX Collider** components on the entity and give each its own PhysX collider shape and properties.

**To create a mesh collider**

1. Create an entity. See [Creating an Entity](creating-entity.md) for details.

1. From the **Entity Inspector**, choose **Add Component** and pick **[Mesh](component-static-mesh.md)**.

1. On the **Mesh** component, set a mesh asset in the **Mesh asset** property.

1. Back in the **Entity Inspector**, choose **Add Component** and pick **PhysX Collider**.
**Note**
When the asset you assigned to the **Mesh** component already holds a PhysX collider mesh asset, the **PhysX Collider** sets its **Shape** to **Physics Asset** and its **PhysX Mesh** to that collider mesh automatically. When more than one PhysX collider mesh asset is present, whichever one is found first goes into the **PhysX Mesh** property.

1. In the **PhysX Collider** properties, confirm that **Shape** is set to **Physics Asset**.

1. For **PhysX Mesh**, confirm the PhysX collider mesh asset you want is selected. To swap the mesh asset, click the **...** button beside **PhysX Mesh**.
![[PhysX Collider component properties for asset and PhysX collision mesh.]]
**Note**
See [FBX Settings PhysX export](fbx-physx-export.md) to generate PhysX collider mesh assets for your project.
**Example**

Rather than a primitive shape, this entity carries a PhysX collider mesh asset on its **PhysX Collider** component.
![[PhysX Collider component with a custom PhysX collider mesh asset to create a custom collider shape.]]

**Note**
To turn an entity dynamic, open the **Entity Inspector**, choose **Add Component**, and pick the **PhysX Rigid Body Physics** component.
Dynamic colliders accept only primitive shapes and convex meshes. Assign a triangle mesh and the collider stops working. With dynamic objects, remember to turn off the **Static** property on your entity's **Transform** component.

### Collider component mode

Collider component mode is where you tune colliders using viewport manipulators. To enter it, head to the **Entity Inspector**, find the PhysX Collider component's properties, and click the **Edit** button sitting at their foot.

**Sub component modes**
Collider component mode offers three editing modes.
+ **Resize** mode scales the collider and works differently for each collider type.

Which manipulator shows up in the viewport during resize mode depends on the collider shape. Primitive colliders display their resize manipulator handles as black squares. **Physics Asset** colliders instead show the usual scale manipulator.
+ **Offset** mode shifts the collider relative to its entity transform.
+ **Rotation** mode spins the collider around the component's **Offset**.

**Resize (Sphere Shape)**
In **Sphere** resize mode, a single linear manipulator drives the **Radius** property.

![[PhysX Collider component mode sphere resize manipulator]]

**Resize (Box Shape)**
**Box** resize mode places six linear manipulators, one per face of the box. Acting together, they set the **Dimensions** property across its width, depth, and height.

![[PhysX Collider component mode box resize manipulator]]

**Resize (Capsule Shape)**
**Capsule** resize mode provides two linear manipulators. The top one drives the **Height** property; the side one drives the **Radius** property.

![[PhysX Collider component mode capsule resize manipulator]]

**Resize (Physics Asset Shape)**
**Physics Asset** resize mode supplies a three-axis scale manipulator.

![[PhysX Collider component mode Physics Asset resize manipulator]]

**Offset**
Offset mode supplies a three-axis translate manipulator.

![[PhysX Collider component mode offset manipulator]]

**Rotation**
Rotation mode supplies a three-axis rotate manipulator.

![[PhysX Collider component mode rotate manipulator]]

**Collider component mode hotkeys**
Collider component mode supports these navigation hotkeys.
+ **1** – Resize mode.
+ **2** – Offset mode.
+ **3** – Rotation mode.
+ **Control + Mouse Wheel Up** – Next mode.
+ **Control + Mouse Wheel Down** – Previous mode.
+ **R** – Reset current mode. Effectively an undo. Cycling through the Resize, Offset, and Rotation modes and pressing R reverts the changes made in whichever mode is current.
+ **Escape** – Exit component mode.

### Colliders as triggers

Triggers let colliders run efficient overlap tests. A collider tagged as a trigger has no forces applied when it intersects another collider. That comes in handy for noticing when something enters a region or when two objects overlap. Detect the overlap through Lua or Script Canvas.

**Note**
Since triggers skip contact resolution, you won't get the contact points between a trigger and another collider.
Triggers don't support triangle meshes.
You can't pair Trigger Area components with PhysX Collider.
