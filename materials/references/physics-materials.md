# Physics Materials, Physx Scene Queries, Render Asynchronous, Shadow Proxies ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Physics materials; PhysX Scene Queries; Render Asynchronous; Shadow Proxies; Standard Fog; Volumetric Fog; Create screen effects.

## Physics materials

### Physics materials

Through properties such as friction and restitution (bounce), physics materials govern a PhysX collider's reaction to collisions. Within Lumberyard you assign a physics material to each PhysX collider and keep those materials in a physics material library that you build using the **Asset Editor**. A single library can hold every physics material for a project, or you can split them into separate libraries by material type.

**Tip**
Keeping everything in one library makes it simpler to view all of a project's physics materials and their properties at once.

**Topics**
+ [Physics material properties](#physics-material-properties)
+ [Create a physics material](#create-a-physics-material)
+ [Assign a physics material library](#assign-a-physics-material-library)
+ [Assign a physics material](#Assign-a-physics-material-collider)
+ [Assign physics materials per face](#assign-physics-materials-per-face)
+ [**Terrain physics materials**](#terrain-physics-materials)

### Physics material properties

![[Physics material interface.]]

****Surface Type****
The physics material's name.

****Dynamic Friction****
The friction coefficient applied while the PhysX collider is in motion.
**0.0**: No friction.

****Static Friction****
The friction coefficient applied while the PhysX collider is at rest.
**0.0**: No friction.

****Restitution****
How much energy the PhysX collider keeps after a collision (bounce).
**0.0**: No bounce.
**1.0**: Maximum bounce.

****Friction combine****
Sets the rule for combining two colliding PhysX colliders' physics-material frictions.
**Average**: Averages the two contacting materials' values. This is the default value.
**Minimum**: Takes whichever contacting material has the lower value.
**Maximum**: Takes whichever contacting material has the higher value.
**Multiply**: Multiplies the two contacting materials' values together.

****Restitution combine****
Sets the rule for combining two colliding PhysX colliders' physics-material restitutions.
**Average**: Averages the two contacting materials' values. This is the default value.
**Minimum**: Takes whichever contacting material has the lower value.
**Maximum**: Takes whichever contacting material has the higher value.
**Multiply**: Multiplies the two contacting materials' values together.

****Debug Color****
What color the physics material shows as in debug view.

**Note**
On a collision, **Friction combine** and **Restitution combine** decide the applied friction and restitution by following this precedence.
**Average**
**Minimum**
**Multiply**
**Maximum**

### Create a physics material

A physics material sets the physical traits of a PhysX collider. Making one begins with building a physics material library.

**To create a physics material**

1. From the **Tools** menu, open Asset Editor.

1. Within the Asset Editor, pick **New**, **Physics Material** under the **File** menu to start a new physics material library.
![[Create a physics material library in the Asset Editor.]]

1. Click the **+** on the right to drop a new physics material into the library.
![[Create a physics material library in the Asset Editor.]]

1. Give the physics material a name through the **Surface Type** property, then set its properties however you like.
**Note**
Repeating the previous two steps lets you put more physics materials into the library.

1. Pick **Save As** from the Asset Editor's **File** menu to store both the library and the physics material.

### Assign a physics material library

You can apply physics materials to a whole PhysX collider, or per face when the PhysX mesh is a triangle mesh. Either way, you start by assigning the library that holds the material you want.

**To assign a physics material library**

1. A default physics material library ships with your project. Whenever a new PhysX collider component is added to an entity, that default library is what gets assigned. Swap the default out by choosing **PhysX Configuration** from the **Tools** menu, then, on the **Global Configuration** tab, clicking the **...** button beside **Default Physics Material Library** to choose a different default.
![[PhysX Configuration, default physics material library.]]
**Note**
The default physics material library can't be deleted. Should it be removed or become invalid, opening the editor automatically generates a fresh library called `SurfaceTypeMaterialLibrary`.

1. Fresh **PhysX Collider** components come with the default physics material library already assigned, shown in gray text within the component properties. Change a collider's assigned library by clicking the **...** button beside **Physics Material - Library** in the **PhysX Collider** component properties. Click the **x** button beside **Physics Material - Library** there to revert to the default physics material library.
![[PhysX Collider, setting the physics material library.]]
**Note**
This same approach sets the physics material library on any component carrying a **Physics Material - Library** property, such as **PhysX Collider**, **PhysX Ragdoll**, **PhysX Character Controller**, and **Terrain Texture Layers**.

### Assign a physics material

With the **Physics Asset** shape chosen and **Physics Materials from Mesh** turned on, this collider's physics material is set automatically from the surface type in the mesh's material. To set it by hand, clear the **Physics Materials from Mesh** property, then apply a material by picking one in the **Mesh Surfaces - Entire object** property list.

![[PhysX Collider, setting the physics material.]]

**Warning**
A known issue exists where swapping physics material libraries across colliders such as **Ragdoll PhysX** components fails to refresh the physics material list to the newly assigned library. Force the list to refresh by clicking another collider and then returning to the original one.

### Assign physics materials per face

Static entities holding PhysX collider triangle mesh assets support per-face physics material assignment. You lay out where materials go by tagging the faces of the triangle collision mesh with placeholder materials inside a content creation application. Each placeholder material's name turns into a physics material property on the collider component.

For more information on creating PhysX collider mesh assets, see [FBX Settings PhysX export](fbx-physx-export.md).

**Note**
Placeholder material names can drive automatic material assignment in Lumberyard if you include an `_` in the name. On PhysX collider mesh assets, the FBX exporter reads placeholder material names as `PropertyName_PhysicsMaterialName`.
A placeholder named `Road` produces a physics material property called **Road** under **Mesh Surfaces** on the collider component.
A placeholder named `Road_Dirt` produces a **Road** property and tries to set the physics material named **Dirt** on it, provided the assigned physics material library holds a material named **Dirt**.

In the case below, the PhysX collider mesh asset carries two placeholder materials, *Mud* and *Grass*. The FBX exporter turns those placeholder names into physics material properties, and matching physics materials get pulled from the physics material library.

![[PhysX Collider, per face physics materials.]]

### **Terrain physics materials**

The default physics material is what terrain receives. Assign materials to the various surface types through the **[Terrain Texture Layers](terrain-texture-layers-intro.md)** editor.

![[Surface ID and Material Library properties in the Terrain Editor.]]

**Note**
Adding terrain physics materials requires a **[PhysX Terrain](component-physx-terrain.md)** component in your scene.
Changing the layer's material is what makes the engine produce a unique surface ID that the physics material can attach to. Layers that share one surface ID have to carry the same physics material.

## PhysX Scene Queries

### PhysX Scene Queries

Physics raycast and shape cast queries let you find out whether a given line segment crosses physics geometry. You might, say, want to learn which object sits in front of another, or check a line of sight. With a shape cast, that line segment takes the form of a chosen shape — a sphere, for example. Every scene query runs against a `Physics::World` object. For more information, see [PhysX World Programming Notes](physx-configuration-physx-world-programming-notes.md).

The methods below use scene queries to locate nearby objects.

**Topics**
+ [Raycast](#physx-scene-queries-raycasts)
+ [Shapecast](#physx-scene-queries-shapecasts)
+ [Overlap](#physx-scene-queries-overlap)

**Note**
Scene queries can carry a performance cost.

### Raycast

Of all the scene queries, raycasts are the one you'll use most. Given a point, a direction, and a distance, a raycast query hands back the nearest collider the ray crossed.

**Example**
Only the pentagon is crossed by the raycast query.

![[Raycast query example in PhysX world.]]

Run a raycast query through the `WorldRequestBus`.

**Example RayCast Closest**

```
Physics::RayCastRequest request;
Physics::RayCastHit result;
WorldRequestBus::BroadcastResult(result, &WorldRequests::RayCast, request);
```

The multiple version also lets you collect every object the ray crosses.

**Example RayCast Multiple**

```
Physics::RayCastRequest request;
vector<Physics::RayCastHit> results;
WorldRequestBus::BroadcastResult(result, &WorldRequests::RayCastMultiple, request);
```

**Note**
How many hits a `RayCastMultiple` query gathers can be capped. Set the **RayCast Buffer Size** property in the **PhysX Configuration** window. For more information, see [World Configuration](physx-configuration-global.md#physx-configuration-global-world).

Properties of the `RayCastRequest` and `RayCastHit` objects are listed in the tables below.

**RayCastRequest Properties**

| Property | Description |
| --- | --- |
| `m_distance` | Maximum distance along the ray to test for intersections. |
| `m_start` | World space point where the ray starts. |
| `m_direction` | Direction to cast the ray. This vector must be normalised. |
| `m_collisionGroup` | Specifies which layers to test against. Use this to test only against specific layers. |
| `m_filterCallback` | Custom callback function provided by the game to filter our specific objects. |
| `m_queryType` | Include either static, dynamic objects, or both. |

**RayCastHit Properties**

| Property | Description |
| --- | --- |
| m_distance | Distance along the ray at which the hit was found. |
| m_position | Position in world space of the hit. |
| m_normal | Normal in world space of the hit surface. |
| `m_body` | Body that was hit. |
| m_shape | Shape on the body that was hit. |
| m_material | Shape on the body that was hit. |

### Shapecast

A shapecast query works much like a raycast, except it also takes a shape alongside the point and direction. That shape is dragged along the ray to sweep out a volume, and anything crossing the volume comes back from the query.

**Example**
Shaped like a sphere, the shapecast query crosses both the rectangle and pentagon entities.

![[Shapecast query example in PhysX.]]

Run a shapecast query through the `WorldRequestBus`.

**Example ShapeCast Closest**

```
Physics::ShapeCastRequest request;
Physics::RayCastHit result;
WorldRequestBus::BroadcastResult(result, &WorldRequests::ShapeCast, request);
```

As with raycasting, a multiple version exists for gathering every object that crosses the volume.

**Example ShapeCast Multiple**

```
Physics::ShapeCastRequest request;
vector<Physics::RayCastHit> results;
WorldRequestBus::BroadcastResult(results, &WorldRequests::ShapeCastMultiple, request);
```

**Note**
How many hits a `ShapeCastMultiple` query gathers can be capped. Set the **Shapecast Buffer Size** value in the **PhysX Configuration** window. For more information, see [World Configuration](physx-configuration-global.md#physx-configuration-global-world).

**ShapeCastRequest Properties**

| Property | Description |
| --- | --- |
| m_distance | Maximum distance along `m_direction` to test. |
| m_start | Transform in world space where the shape cast begins. |
| `m_direction` | Direction to cast. The vector must be normalised. |
| m_shapeConfiguration | Shape that should be swept along the ray. |
| m_collisionGroup | Specifies which layers to test against. Use this property to test only against specific layers. |
| m_filterCallback | Custom callback function provided by the game to filter out specific objects. |
| `m_queryType` | Includes static, dynamic, or both. |

### Overlap

Overlap queries are the simplest, since they skip direction and distance entirely. An overlap query just returns every object crossing a shape at a given spot in the world. Only a multiple version of this method exists.

**Example**
The overlap query is a sphere shape crossing both entities.

![[Overlap query example in PhysX.]]

**Example Overlap Closest**

```
Physics::OverlapRequest request;
vector<Physics::OverlapHit> results;
WorldRequestBus::BroadcastResult(results, &WorldRequests::Overlap, request);
```

**Note**
How many hits an `Overlap` query gathers can be capped. Set the **Overlap Query Buffer Size** value in the **PhysX Configuration** window. For more information, see [World Configuration](physx-configuration-global.md#physx-configuration-global-world).

**OverlapRequest Properties**

| Property | Description |
| --- | --- |
| m_pose | Transform in world space of the shape. |
| `m_shapeConfiguration` | Shape to use for the overlap. |
| `m_collisionGroup` | Specifies which layers to test against. Use this to test only against specific layers. |
| `m_filterCallback` | Custom callback function provided by the same to filter out specific entities. |
| `m_queryType` | Includes static, dynamic, or both. |

**OverlapHit Properties**

| Property | Description |
| --- | --- |
| `m_body` | Body that was hit. |
| `m_shape` | Shape on the body that was hit. |
| `m_material` | Material on the shape that was hit. |

## Render Asynchronous

### Render Asynchronous

Queues up every procedural material with outstanding parameter changes so each can regenerate its texture maps. Because that work happens asynchronously, the textures refresh over the course of a few frames. Reach for this node — rather than the **[Render Synchronous](render-synchronous-node.md)** node — when the changes occur during gameplay.

What comes back from the node is a **Render ID**; feed it to the **[On Render Finished](on-render-finished-node.md)** node to learn when the textures have finished refreshing. You'd only want this if some other action has to line up with the texture update.

Leave the **Force** parameter off and the node updates only those procedural materials not already mid-render. That's the setting to use when you refresh procedural materials each frame; otherwise the render queue can pile up and fall behind.

Turn the **Force** parameter on and the node will render the changes no matter what. Pick this for the occasional procedural-material update, or for a closing update after you've been refreshing every frame and want to be certain the last one isn't dropped.

A sample script using the **Render Asynchronous** node lives at the [example script](script-canvas-procedural-material-nodes.md#example-brick-wall-render-asynchronous-script).

**Note**
Should the **Set Input <Type>** nodes leave a procedural material untouched — meaning it carries no pending parameter changes — the **Render Asynchronous** node passes over that material.

**Contents**
+ [Inputs](#render-asynchronous-node-input)
+ [Outputs](#render-asynchronous-node-output)

![[RenderAsynchronous node schedule updates for pending changes for a procedural material.]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Force | Boolean | Forces the render to be scheduled. Specify `false` for better performance on high frequency updates. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Render ID | Number | Unique ID for the scheduled render process. The value is 0 if a render was not scheduled. |

## Shadow Proxies

### Shadow Proxies

A shadow proxy slashes the performance cost of shadows by standing in dedicated low-polygon geometry to throw an object's shadow while the visual difference stays slight. They double as a tool for cutting down shadow artifacts, since you control which geometry is allowed to cast shadows.

Bear in mind that a shadow proxy mesh sitting very close to the RenderMesh can produce self-shadow artifacts.

Your DCC tool needs no material setup at all. The work happens in the Material Editor instead, where you configure the shadow proxy on the material. Give the shadow proxy its own submaterial, drop **Opacity** to 0, and confirm that **No Shadow** stays cleared (its default).

That shadow proxy also has to be parented as a child node under the RenderMesh, and it needs a material ID all to itself.

Configure the RenderMesh material as usual, with one exception: under the **Advanced** properties, turn on the **No Shadow** option. That tells Lumberyard to draw the shadows from the shadow proxy rather than the RenderMesh.

## Standard Fog

### Standard Fog

The standard fog system in Lumberyard copes with sunlight that casts dynamic shadows along with exponential height-based fog density. That said, where fog grows thick its look can diverge between opaque and transparent materials.

To produce fog effects, attach the **Fog Volume** component to an entity. For more information, see the **[Fog Volume](component-fog-volume.md)** component.

**Topics**
+ [Setting Global (Time of Day) Fog](weather-fog-global.md)
+ [Using Fog Volumes](weather-fog-volumes.md)
+ [Console Variables for Fog](rendering-graphics-fog-cvar.md)

## Volumetric Fog

### Volumetric Fog

For volumetric fog, volume textures act as a view-frustum-shaped [voxel] buffer that holds the incoming light and its properties. It handles regular lights and sunlight with dynamic shadows, environment probes, and ambient light, and it lets fog density vary as well. On top of that, it applies volumetric fog correctly across both opaque and transparent materials.

**Example**
Here, volumetric fog has been switched off.

![[Volumetric fog disabled]]

**Example**
Here, volumetric fog has been switched on.

![[Volumetric fog enabled]]

To produce fog effects, attach the **Fog Volume** component to an entity. For more information, see the **[Fog Volume](component-fog-volume.md)** component.

How light components play into volumetric fog is up to you. For more information, see [Light Component Fog Properties](component-fog-volume.md#fog-component-light-property).

You can also drop a particle emitter into your level with the **Particle Editor** to thicken the fog over an area. For more information, see the **Volume Fog** and **Volume Thickness** parameters for the **Advanced Attribute** in the [Particles Attributes Reference](particle-editor-reference.md).

For localized patches of nonvolumetric fog, see [Using Fog Volumes](weather-fog-volumes.md).

**Topics**
+ [Best Practices for Volumetric Fog](rendering-graphics-fog-volumetric-bp.md)
+ [Setting Global (Time of Day) Volumetric Fog](rendering-graphics-fog-volumetric-global.md)
+ [Console Variables for Volumetric Fog](rendering-graphics-fog-volumetric-console-variables.md)

## Create screen effects

### Create screen effects

At the heart of Lumberyard's rendering technology is a modern, physically-based shading core. It renders materials from real-world physical parameters — base color, metallicity, smoothness, and specularity among them — so you can reach realistic results using the very same physically-based parameters found in top-tier film rendering pipelines.

Surrounding that core is a generous toolkit of the real-time lighting, shading, special-effects, and post-effects features people lean on most: physical lights, global illumination, volumetric fog, procedural weathering, particle systems, dynamic real-time shadows, motion blur, [bokeh] depth of field, post color correction, and beyond.

Because Lumberyard's rendering engine is woven tightly into Lumberyard Editor, the visual fidelity and performance your game reaches are exactly what you see in the editor. Whatever you change in the editor shows up at once in the fully rendered scene, which makes for instant feedback and fast iteration.

Lumberyard's rendering technology aims to wring the most out of today's high-end PC and console operating systems, yet it stays compatible with older hardware by dialing graphical features and fidelity down without sacrificing the core visuals of your scene.

**Topics**
+ [Working with camera screen effects](rendering-graphics-cameras.md)
+ [Temporal Antialiasing and Supersampling](graphics-rendering-anti-aliasing.md)
+ [Voxel-based Global Illumination (SVOGI)](rendering-graphics-svogi.md)
+ [Fog Systems](rendering-graphics-fog-intro.md)
+ [Render Nodes](graphics-rendering-rendernode.md)
+ [Generating Stars .dat File](graphics-rendering-stars.md)
+ [Building DirectX 12 Supported Applications](graphics-rendering-directx.md)
