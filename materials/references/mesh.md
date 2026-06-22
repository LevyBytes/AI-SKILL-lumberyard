# Mesh, Ui Canvas On Mesh, Vegetation Layer Spawner, Video Playback Bink

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Mesh; UI Canvas on Mesh; Vegetation Layer Spawner; Video Playback Bink.

## Mesh

### Mesh

Attaching the **Mesh** component to an entity is how you give that entity visible geometry. The component exposes the central controls and options behind Lumberyard's core rendering features. Meshes (`.cgf`) are the geometry type it supports.

### Mesh Component Properties

![[Mesh component properties in Lumberyard Editor]]

These are the properties of the **Mesh** component:

****

| Property | Description |
| --- | --- |
| Visible | The entity shows up. |
| Mesh asset | Points to the asset file for the mesh entity. |
| Material override | Points to a material that overrides the default. |
| Opacity | How transparent the entity is. |
| Max view distance | The farthest distance from which this entity stays visible. |
| View distance multiplier | Tunes the maximum view distance. At `1.0`, the default maximum view distance applies. As an example, `1.1` stretches the default by 10%. |
| LOD distance ratio | Sets how the level of detail (LOD) ratio changes with distance. |
| Cast shadows | Throws shadow maps. |
| Use VisAreas | Lets vis areas govern the component's visibility. |

### Advanced

Which advanced properties the **Mesh** component exposes depends on whether the mesh is static or dynamic.
+ A mesh counts as dynamic when the **Static** property on the **Transform** component is left unset — the default state for a new entity. Dynamic meshes have no effect on nav meshes.
+ A mesh counts as static when the **Static** property on the **Transform** component is set. Static objects help with more optimal paths while rendering and processing, so creating static meshes wherever you can is recommended. A static mesh only moves or deforms when its **Receive Wind** or **Deformable Mesh** properties are set.

For further detail, see [Transform Component Properties](component-transform.md#component-transform-properties).

#### Advanced Properties for Dynamic Meshes

When your mesh is dynamic, the **Mesh** component carries the advanced properties below.

![[Advanced Mesh component properties for a dynamic mesh in Lumberyard Editor]]

****

| Property | Description |
| --- | --- |
| Receive wind | Responds to wind. |
| Accept decals | Takes on decals. |
| Deformable mesh | Permits static mesh assets carrying particular dynamic data to deform. For instance, you might have a deforming mesh asset that stays in place. |

#### Advanced Properties for Static Meshes

When the mesh is static, the **Mesh** component carries the advanced properties below.

![[Advanced Mesh component properties for a static mesh in Lumberyard Editor]]

****

| Property | Description |
| --- | --- |
| Rain occluder | Halts or blocks dynamic raindrops. |
| Affect dynamic water | Stirs up ripples in dynamic water. |
| Receive wind | Responds to wind. |
| Accept decals | Takes on decals. |
| Affect navmesh | Influences navmesh generation. |
| Visibility occluder | Blocks other objects from view. |
| Deformable mesh | Permits static mesh assets carrying particular dynamic data to deform. For instance, you might have a deforming mesh asset that stays in place. |
| Affects GI | Influences global illumination results. |

**Note**
Turn on the **Receive wind** or **Deformable mesh** settings and the entity's **Transform** component stays **Static**, yet the mesh itself is treated as dynamic.

## UI Canvas on Mesh

### UI Canvas on Mesh

The **UI Canvas on Mesh** component lets you set a UI canvas onto a component entity out in the 3D world, where a player can interact with it through ray casts. Pair this component with the [**UI Canvas Asset Ref**](component-ui-canvas-asset-ref.md) component.

For more on putting the **UI Canvas Asset Ref** component to use, see [Placing UI Canvases in the 3D World](ui-editor-placing-canvases-3d.md).

### UI Canvas on Mesh Component Properties

These are the properties of the UI Canvas on Mesh component:

**Render target override**
In straightforward cases, you can leave this property empty. The UI canvas names a render target, and on the 3D mesh's material that same render target works as a texture name.
Turn to the **Render target override** property when you need two separate instances of one UI canvas that the user can drive into different states. The **UiIn3DWorld** level in the **Samples Project** demonstrates exactly this case.

![[Image NOT FOUND]]

## Vegetation Layer Spawner

### Vegetation Layer Spawner

Turn to the **Vegetation Layer Spawner** component to set out areas and rules for procedurally scattering dynamic vegetation or other static meshes throughout your Lumberyard level.

Before the **Vegetation Layer Spawner** component will work, the **Vegetation** gem has to be enabled.

The **Vegetation Layer Spawner** component lets you do the following:
+ Generate vegetation inside a user-defined area at runtime
+ Tune layer settings that decide the depth, or relative ordering, in which vegetation layers get applied
+ (Optional) Bring in modifier and filter components to vary the placed vegetation
+ (Optional) Use selector components to decide which vegetation assets land at a given spot
+ Govern the preview settings for attached components
+ Take on behavior inherited from a parent **Vegetation Layer Blenders** component

When you use the **Vegetation Layer Spawner** component, include these required components:
+ A **Shape** or **Vegetation Reference Shape** component to mark out the vegetation's spawn area
+ The **Vegetation Asset List** component to enumerate mesh assets, material assets, and other settings for the vegetation

These optional components alter how the **Vegetation Layer Spawner** component behaves:
+ **Vegetation Filter** components apply assorted conditions to decide whether vegetation is created
+ **Vegetation Modifier** components alter how generated vegetation looks
+ **Vegetation Selector** components pick which asset descriptors are chosen for creation

For details on putting the **Vegetation Layer Spawner** to use, see [Dynamic vegetation](dynamic-vegetation-intro.md).

## Video Playback Bink

### Video Playback Bink

The **Video Playback Bink** component lets an entity show a video inside your Lumberyard level. As one use, a flat or plane entity can stand in for a movie screen. Attach the component to the entity and point it at the Bink video file you want shown.

A video can also run on a level loading screen. See [Defining Game and Level Load Screens](ui-editor-load-screens.md) for the details.

Through Script Canvas or Lua scripting, you can drive playback, pausing, or stopping in response to what the player does.

### Prerequisites

Using the **Video Playback Bink** component requires the following:
+ Acquire a Bink license. Reach out to [RAD Game Tools] about how to license Bink.
+ Install the **Video Playback Bink** gem along with the Bink libraries into the gem.
**Note**
Access to this gem depends on having a Bink license. The gem ships with installation instructions.
+ Turn on the **Video Playback Bink** gem for your game project. See [Enabling Gems](gems-system-using-project-configurator.md).
+ Rebuild your game project.

**Topics**
+ [Prerequisites](#prerequisites-videoplayback-bink-component)
+ [Using the Video Playback Bink Component](#component-videoplayback-bink-instructions)
+ [Lua Bindings for Video Playback Bink](#component-videoplayback-bink-lua)

### Using the Video Playback Bink Component

Once you've worked through the [Prerequisites](#prerequisites-videoplayback-bink-component), the **Video Playback Bink** component is ready to use.

The `.bk2` format and the Bink codec are what video playback supports here.

A basic **Video Playback Bink** component setup involves:
+ Add a **Camera** component
+ Add a **Mesh** and **Video Playback Bink** component
+ Configure your material

**To use the Video Playback Bink component**

1. When your scene has no camera yet, drop a **[Camera](component-camera.md)** component at the spot where the video playback will sit.

The camera is what you'll use to look at your video playback. Make sure it points toward where the video playback component is placed.

1. Create an entity. See [Creating an Entity](creating-entity.md) for more.

1. With the [Entity Inspector](component-entity-inspector.md), attach a **[Mesh](component-static-mesh.md)** component to your entity.

1. On the **Mesh** component, pick a **Mesh asset**. The video renders onto this asset. A cube or plane works well as a test mesh.

1. Attach the **Video Playback Bink** component to that same entity.

1. Within the **Video Playback Bink** component, choose the video to display under **Video**.

1. In **Texture name**, type a dollar sign ($) followed by a name for the texture. Any name works, but the leading $ is required to mark it as a render target. As an example, **$videotest** is valid while **videotest** is not.

1. Under **Frame queue ahead count**, set how many frames should be buffered.

A value between `1` and `3` is what we suggest.

Buffering far too many frames (say, **100** frames) can eat memory and degrade performance.

1. Open the [Material Editor](mat-intro.md).

1. Click the**Add New Item** icon to make a material. Give it a meaningful name such as **myvideomaterial**.

1. Under **Texture Maps**, on the **Diffuse** line, type the value from your video component's **Texture name** field. The $ character must be included.

1. Shut the **Material Editor** and head back to the [Entity Inspector](component-entity-inspector.md). On the **Mesh** component, set the **Material override** property to the material you just made.

With Lua scripting, you can have the video begin playing as your game starts.

### Lua Bindings for Video Playback Bink

Lua bindings let you talk to video playback components you've dropped into your scene through code. Lua gives you a means to build elaborate logic around playing, pausing, and stopping videos.

### Global Functions

These functions expose programming interfaces into the video playback systems.

#### VideoPlaybackRequestBusSender

**Parameters**
`EntityID`

**Return**
Returns the `VideoPlaybackRequestBusSender` object tied to the given entity. See [VideoPlaybackRequestBusSender Object](#component-videoplayback-bink-videoplaybackrequestbussender) for more.

#### VideoPlaybackNotificationBusHandler

Surfaces callbacks into your Lua script that fire on events that occur while the video plays.

See [VideoPlaybackNotificationBusHandler Object](#component-videoplayback-bink-videoplaybacknotificationbushandler) for more.

**Parameters**
`Table` – The Lua table you want the callback functions exposed on. Pass `self` to expose them to the current Lua script.
`EntityId` –

**Return**
Returns the `VideoPlaybackRequestBusSender` object tied to the given entity. See [VideoPlaybackRequestBusSender Object](#component-videoplayback-bink-videoplaybackrequestbussender) for more.

### VideoPlaybackRequestBusSender Object

The `VideoPlaybackRequestBusSender` object holds functions you use to issue requests to the video playback component.

`Bool IsPlaying()`
Yields `true` for as long as the video is running. A paused or stopped video yields `false`.

`Void Play()`
Plays the video. With nothing selected, or playback already in progress, this accomplishes nothing.

`Void Pause()`
Pauses the video. There's no effect when it is already paused.

`Void Stop()`
Brings the video to a halt and keeps the last frame on screen. A subsequent play begins again from frame one. If it's already halted, nothing changes; from playing or paused, it halts.

`Void EnableLooping(Bool)`
Decides if the video loops around to its beginning by itself after the end is reached. Provide `true` to enable looping and `false` to disable it. Looping defaults to disabled.

`Void SetPlaybackSpeed(Float)`
Decides how quickly the video runs. By way of example: **1.0** plays normally, **0.5** at half pace, **2.0** at twice, and so on.
Exercise care choosing the speed. Too high a value can render playback choppy.

### VideoPlaybackNotificationBusHandler Object

The `VideoPlaybackNotificationBusHandler` object surfaces callback functions to your Lua script that fire on events happening during video playback.

`Void OnPlaybackStarted()`
Triggered as video playback commences.

`Void OnPlaybackPaused()`
Triggered upon a pause in video playback. A stop does not set it off.

`Void OnPlaybackStopped()`
Triggered when a user halts video playback. If the clip plays through to the end without looping enabled, it stays untriggered.

`Void OnPlaybackFinished()`
Invoked once every frame of the video has played. It isn't invoked when the user manually stops playback. With looping enabled, it fires each time the video loops.
