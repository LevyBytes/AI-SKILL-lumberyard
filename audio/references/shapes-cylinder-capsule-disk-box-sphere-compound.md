# Shapes Cylinder Capsule Disk Box Sphere Compound, Video Playback

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Shapes: Cylinder, Capsule, Disk, Box, Sphere, Compound; Video Playback.

## Shapes: Cylinder, Capsule, Disk, Box, Sphere, Compound

### Shapes: Cylinder, Capsule, Disk, Box, Sphere, Compound

Attach shape components to entities whose other components depend on shapes.

For instance, add shape components to your entities so they can define volumes for the cases below:
+ Build a trigger volume with the**[Trigger Area](component-triggerarea.md)** component. Any entity that enters the volume sets off an action.
+ Build a collision volume with the **[PhysX Collider](component-physx-collider.md)** component. Entities striking the collision volume react to the hit, for example by slowing or bouncing back.
+ Set up reverb or echo with the **[Audio Environment](component-audio-environment.md)** component.
+ Mark out an audio area with the **[Audio Trigger](component-audio-trigger.md)** component so a particular sound plays in that part of the level.

**Note**
Only a single shape component can go on one entity. When an entity needs more than one shape, give it child entities.

A generic `ShapeService` ships with every shape component and exposes the behavior shared by all shapes. Each shape additionally offers a more specific service, for example `BoxShapeService` or `SphereShapeService`.

These are the shapes and properties that the **Shape** component covers:

**Topics**
+ [Scaling Shapes](#component-shape-scaling)
+ [Box Shape Component Properties](#box-shape-component-properties)
+ [Capsule Shape Component Properties](#capsule-shape-component-properties)
+ [Compound Shape Component Properties](#compound-shape-component-properties)
+ [Cylinder Shape Component Properties](#cylinder-shape-component-properties)
+ [Disk Shape Component Properties](#disk-shape-component-properties)
+ [Sphere Shape Component Properties](#sphere-shape-component-properties)
+ [Request EBus Interface](#shape-component-ebuses)

### Scaling Shapes

The recommended way to scale a shape is to edit the shape component's own properties, for instance **Dimensions**, **Height**, and **Radius**.

![[Scale a Box Shape by adjusting its Dimensions values. Scale a Cylinder Shape by adjusting its Height and Radius values.]]

**Tip**
Edit the shape component's properties rather than the [Scale tool](lumberyard-editor-toolbars.md#lumberyard-editor-toolbars-editmode), which instead alters the entity's **[Transform](component-transform.md)** component.

**Example**
The examples below show the different kinds of scaling:

1. With nonuniform scaling, editing an entity's transform scale gives **X**, **Y**, and **Z** different values.

1. With uniform scaling, **X**, **Y**, and **Z** all share one value.

1. With uniform normalized scaling, every scale value equals `1`.

![[Nonuniform scaling (1), where X, Y, and Z have different values. Uniform scaling (2), where X, Y, and Z values are the same (in this case, 4). Uniform normalized scaling (3), where X, Y, and Z values are all 1.]]
When an entity has been scaled nonuniformly, rendering and intersection tests fall back on the largest element of the scale vector. That can function, but the recommended approach is a uniform and ideally normalized (`1`, `1`, `1`) transform scale, like the third example.

### Box Shape Component Properties

![[The box shape component properties in Lumberyard Editor.]]

These are the properties on the **Box Shape** component.

****

| Name | Description |
| --- | --- |
| Visible | Keeps the component shown in the viewport even when its entity isn't selected. |
| Game View | Draws the box shape in game mode inside Lumberyard Editor. Press **Ctrl+G** to enter game mode. |
| **Shape Color** | Picks the color the shape renders in. |
| Dimensions | The shape's size along all three axes in local space.  When the **[Transform](component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |
| **Edit** | Choosing Edit locks the component for editing. For more information, see [Editing Components in the Viewport](edit-mode-for-components.md). |

The **Box Shape** component also brings its own Component Mode, with one linear manipulator per axis.

![[Box Shape component in the viewport.]]

### Capsule Shape Component Properties

![[The Capsule Shape component properties in Lumberyard Editor.]]

These are the properties on the **Capsule Shape**component.

****

| Name | Description |
| --- | --- |
| Visible | Keeps the component shown in the viewport even when its entity isn't selected. |
| Game View | Draws the shape in game mode. Press **Ctrl + G** to enter game mode. |
| **Shape Color** | Picks the color the shape renders in. |
| Height | The capsule's full end-to-end height, counting the cylinder plus both caps.  When the **[Transform](component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |
| Radius | The capsule's radius. When the **[Transform](component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |

### Compound Shape Component Properties

![[The Compound Shape component properties in Lumberyard Editor.]]

The **Compound Shape** component lets you merge several shapes into one complex object for a physics collider, a trigger shape, or any other shape-based use. Those individual shapes may or may not be children of the entity that holds the **Compound Shape** component.

**Note**
For the shapes to move together with the compound shape, make them child entities.
For the shapes to move on their own, separately from the entity with the compound shape, don't make them child entities.
On EBus (event bus) requests, compound shapes serve the full shape component bus. Each shape you add, though, raises the cost of requests such as `IsPointInside`.

Here are the **Compound Shape** properties.

****

| Name | Description |
| --- | --- |
| Child Shape Entities | Lists the entities and their shapes that form the compound shape. They may or may not be children of the entity holding the compound shape. |

### Cylinder Shape Component Properties

![[The Cylinder Shape component properties in Lumberyard Editor.]]

These are the properties on the **Cylinder Shape** component.

****

| Name | Description |
| --- | --- |
| Visible | Keeps the component shown in the viewport even when its entity isn't selected. |
| Game View | Draws the shape in game mode inside Lumberyard Editor. Press **Ctrl + G** to enter game mode. |
| **Shape Color** | Picks the color the shape renders in. |
| Height | The cylinder's height. When the **[Transform](component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |
| Radius | The cylinder's radius. When the **[Transform](component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |

### Disk Shape Component Properties

![[See the disk shape component properties in Lumberyard Editor.]]

Here are the **Disk Shape** properties.

****

| Name | Description |
| --- | --- |
| Visible | Keeps the component shown in the viewport even when its entity isn't selected. |
| Game View | Draws the shape in game mode inside Lumberyard Editor. Press **Ctrl + G** to enter game mode. |
| **Shape Color** | Picks the color the shape renders in. |
| Radius | The disk's radius.  When the **[Transform](component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |

### Sphere Shape Component Properties

![[See the sphere shape component properties in Lumberyard Editor.]]

Here are the **Sphere Shape** properties.

****

| Name | Description |
| --- | --- |
| Visible | Keeps the component shown in the viewport even when its entity isn't selected. |
| Game View | Draws the shape in game mode inside Lumberyard Editor. Press **Ctrl + G** to enter game mode. |
| **Shape Color** | Picks the color the shape renders in. |
| Radius | The sphere's radius.  When the **[Transform](component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |

### Request EBus Interface

Every shape component reaches two distinct request buses. The first, `ShapeComponentRequestsBus`, hands back general details about the shape component. The second, [`ShapeNameComponentRequestsBus`](#component-shape-components-request-bus), hands back the property configuration for a given shape.

Through the event bus interface, the request functions below let you communicate with the other components in your game.

For more information, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### ShapeComponentRequestsBus

The `ShapeComponentRequestsBus` is described in the table below.

****

| Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| DistanceFromPoint | Hands back the smallest distance from a given point to the shape. | `point` – Vector3 point to calculate distance from. | Distance from point to shape. Type: Float | Yes |
| DistanceSquaredFromPoint | Hands back the smallest squared distance from a given point to the shape. | `point` – Vector3 point to calculate square distance from. | Square distance from point to shape. Type: Float | Yes |
| GetEncompassingAabb | Hands back an `AABB` that wraps the whole shape. | None | AZ::Aabb that encompasses the shape. | No |
| GetShapeType | Hands back the component's specified shape type. | None | `AZ::Crc32(shape_name)` For example:  `AZ::Crc32("Box")` | `AZ::Crc32("Sphere")` `AZ::Crc32("Capsule")` `AZ::Crc32("Cylinder")` Yes |
| IsPointInside | Tests whether a given point falls inside or outside a shape. | `point` – Vector3 point to check. | Reports whether the point lies inside or outside the shape. Type: Boolean | Yes |

### ComponentRequestsBus

Each shape component carries its own event bus for reaching that specific shape. These buses share similar functions and differ only by the shape type they request.

#### BoxShapeComponentRequestsBus

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetBoxConfiguration | Hands back the BoxShape's configuration. | None | BoxShapeConfiguration object that contains the configuration for the box shape. | Yes |

#### CapsuleShapeComponentRequestsBus

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetCapsuleConfiguration | Hands back the `CapsuleShape`'s configuration. | None | `CapsuleShapeConfiguration` object that contains the configuration for the capsule shape. | Yes |

#### CompoundShapeComponentRequestsBus

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetCompoundShapeConfiguration | Hands back the `CompoundShape`'s configuration. | None | `CompoundShapeConfiguration` object that contains the configuration for the compound shape. | Yes |

#### CylinderShapeComponentRequestsBus

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetCylinderConfiguration | Hands back the `CylinderShape`'s configuration. | None | CylinderShapeConfiguration object that contains configuration for the cylinder shape. | Yes |

#### SphereShapeComponentRequestsBus

****

| Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetSphereConfiguration | Hands back the `SphereShape`'s configuration. | None | `SphereShapeConfiguration` object that contains the configuration for the sphere shape. | Yes |

### ShapeComponentNotificationsBus

A single notification bus, `ShapeComponentNotificationsBus`, is shared by all shapes.

****

| Notification Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| OnShapeChanged | Lets listeners know the shape component has been updated. | `ShapeChangeReasons` – Indicates whether the shape was updated from a transform change or a shape parameter change. | Void | Yes |

## Video Playback

### Video Playback

The **Video Playback** component lets an entity show a video inside your Lumberyard level. As one use, a flat or plane entity can stand in for a movie screen. Attach the component to the entity and point it at the video file you want shown.

A video can also run on a level loading screen. See [Defining Game and Level Load Screens](ui-editor-load-screens.md) for the details.

Through Script Canvas or Lua scripting, you can drive playback, pausing, or stopping in response to what the player does.

### Prerequisites

Using the **Video Playback** component requires the following:
+ Install either FFmpeg or LibAV.
+ Turn on the **Video Playback** gem for your game project. See [Enabling Gems](gems-system-using-project-configurator.md).
+ Rebuild your game project.

**Important**
The current Lumberyard release needs two extra steps before FFmpeg works.
Inside the file `\dev\Gems\VideoPlayback\Code\Source\decoder.h`, add this preprocessor directive at line 32.

```
   #pragma warning(disable : 4996)
   ```
That directive turns off the FFmpeg-related compilation warnings that would otherwise be promoted to errors.
After the project finishes compiling, copy the `.dll` files yourself from `\3rdParty\FFmpeg\3.2\bin\` over to the build output folder `\dev\Bin64vc141_or_vc142`

The video can additionally be configured for visual stereo (this is not audio stereo). Verifying this feature requires a virtual reality head mounted display (HMD).

**Note**
The **Video Playback** component has no audio support at present, though you can fire off audio playback on its own if you want sound alongside the video.

**Topics**
+ [Prerequisites](#prerequisites-video-playback-component)
+ [Setting Up Video Playback](#component-videoplayback-setup)
+ [Using the Video Playback Component](#component-videoplayback-instructions)
+ [Setting Up Stereo Video Playback](#component-videoplayback-stereo)
+ [Lua Bindings for Video Playback](#component-videoplayback-lua)

### Setting Up Video Playback

Getting video playback working in Lumberyard starts with installing either FFmpeg or LibAV.
+ When both are present, FFmpeg is the one Lumberyard chooses.
+ To go with LibAV instead, take out FFmpeg and refer to [Installing LibAV](#install-libav).

**Note**
A license may be needed for some third-party software. Read the terms of service before you install it.

### Installing FFmpeg

These steps walk through installing FFmpeg for Lumberyard.

**To install FFmpeg**

1. From the [FFmpeg] download page, find a Windows build.

1. Grab a developer build (occasionally called a "shared" build) that ships with `bin`, `include`, and `lib` directories. Unzip the files.

1. Go to `lumberyard_version/3rdParty` and make a directory called `FFmpeg`.

1. Within **FFmpeg**, add a directory named `3.2`.
**Note**
The directory has to be called `3.2` no matter which FFmpeg version you happen to have.

1. Place the `bin`, `include`, and `lib` folders into the `lumberyard_version/3rdParty/FFmpeg/3.2` directory.

1. Launch Lumberyard Setup Assistant and confirm on the **Install optional SDKs** page that FFmpeg is detected.

### Installing LibAV

These steps walk through installing LibAV for Lumberyard.

**To install LibAV**

1. Open the LibAV Windows builds download page.

1. Pick the **release-lgpl** build and pull down the newest x86_64 LibAV. At the time of writing, the most recent build is version 11.7.7.

1. Go to `lumberyard_version/3rdParty` and make a directory called `libav`.

1. Inside the `libav` directory, add a directory named `11.7`.
**Note**
The directory has to be named `11.7` no matter which LibAV version you happen to have.

1. Unpack the `.7z` file into the `11.7` directory.
**Note**
Opening and extracting `.7z` files calls for a 7z tool, for example 7-Zip.

After extraction, the `11.7` directory should contain:
   + A directory named `usr`
   + `config.log`
   + `md5sum`

1. Launch Lumberyard Setup Assistant and confirm on the **Install optional SDKs** page that LibAV is detected.

### Using the Video Playback Component

Once you've worked through the [Prerequisites](#prerequisites-video-playback-component), the **Video Playback** component is ready to use.

The container formats supported by video playback are:
+ `.mp4`
+ `.mkv` (recommended)
+ `.webm` (recommended)

The codecs supported by video playback are:
+ `h.264`
+ `h.265`
+ `VP8` (recommended)
+ `VP9` (recommended)

A basic **Video Playback** component setup involves:
+ Add a **Camera** component
+ Add a **Mesh** and **Video Playback** component
+ Configure your material

**To use the Video Playback component**

1. When your scene has no camera yet, drop a **[Camera](component-camera.md)** component at the spot where the video playback will sit.

The camera is what you'll use to look at your video playback. Make sure it points toward where the video playback component is placed.

1. Create an entity. See [Creating an Entity](creating-entity.md) for more.

1. With the [Entity Inspector](component-entity-inspector.md), attach a **[Mesh](component-static-mesh.md)** component to your entity.

1. On the **Mesh** component, pick a **Mesh asset**. The video renders onto this asset. A cube or plane works well as a test mesh.

1. Attach the **Video Playback** component to that same entity.

1. Within the **Video Playback** component, choose the video to display under **Video**.

1. In **Texture name**, type a dollar sign ($) followed by a name for the texture. Any name works, but the leading $ is required to mark it as a render target. As an example, **$videotest** is valid while **videotest** is not.

1. Under **Frame queue ahead count**, set how many frames should be buffered.

A value between `1` and `3` is what we suggest.

Buffering far too many frames (say, **100** frames) can eat memory and degrade performance.

1. Open the [Material Editor](mat-intro.md).

1. Click the **Add New Item** icon to make a material. Give it a meaningful name such as **myvideomaterial**.

1. Under **Texture Maps**, on the **Diffuse** line, type the value from your video component's **Texture name** field. The $ character must be included.

1. Shut the **Material Editor** and head back to the [Entity Inspector](component-entity-inspector.md). On the **Mesh** component, set the **Material override** property to the material you just made.

With Lua scripting, you can have the video begin playing as your game starts.

### Setting Up Stereo Video Playback

Make sure you've finished the setup in [Setting Up Video Playback](#component-videoplayback-setup) before you start setting up stereo video playback.

With stereo video playback, the video shows each eye a slightly different image, which gives a 3D sense. Here *stereo* describes visual stereo only; the video playback component does not handle audio. Although audio isn't supported and has to be synchronized from outside, spatialized audio can still be played back. That requires the full, commercial Wwise build together with a 3D spatializer plugin like Oculus Spatializer or RealSpace 3D.

For stereo video playback, the source video file itself has to be authored for stereo. A top-bottom or bottom-top layout is what Lumberyard accepts. Confirming the video actually plays in stereo requires a VR headset.

To set up stereo video playback, walk through [Using the Video Playback Component](#component-videoplayback-instructions). Only these parts of the setup differ:
+ You must use a source video file with 3D or stereo information
+ Begin with the **Stereo Layout** property at **Auto-Detect**. Should auto-detection fail, set it by hand to **Top-Bottom** or **Bottom-Top**.

Every supported video file is expected to carry its stereo layout in metadata. That said, it isn't mandatory and your encoder might not have added it. To inject stereo metadata into your video, see .

On entering game mode (with **Ctrl G**), the left eye of your video should appear. If it doesn't, adjust your **Stereo layout** setting.

Confirming stereo playback means entering VR mode. Click **VR Preview** in the lower right corner of the viewport to enter it. Then hit **Ctrl G** for game mode. If the **VR Preview** button is disabled, or VR preview won't start, check that your VR headset runs outside Lumberyard and then relaunch the Lumberyard editor.

Stereo video costs a lot of resources. Since the video usually sits near the player, flaws and artifacts in it are easy to spot. Counter that by using higher resolution videos where you can. To stay within your resource budget, avoid running more than one or two high resolution stereo videos simultaneously.

### Lua Bindings for Video Playback

Lua bindings let you talk to video playback components you've dropped into your scene through code. Lua gives you a means to build elaborate logic around playing, pausing, and stopping videos.

### Global Functions

These functions expose programming interfaces into the video playback systems.

#### VideoPlaybackRequestBusSender

**Parameters**
`EntityID`

**Return**
Returns the `VideoPlaybackRequestBusSender` object tied to the given entity. See [VideoPlaybackRequestBusSender Object](#component-videoplayback-videoplaybackrequestbussender) for more.

#### VideoPlaybackNotificationBusHandler

Surfaces callbacks into your Lua script that fire on events that occur while the video plays.

See [VideoPlaybackNotificationBusHandler Object](#component-videoplayback-videoplaybacknotificationbushandler) for more.

**Parameters**
`Table` – The Lua table you want the callback functions exposed on. Pass `self` to expose them to the current Lua script.
`EntityId` –

**Return**
Returns the `VideoPlaybackRequestBusSender` object tied to the given entity. See [VideoPlaybackRequestBusSender Object](#component-videoplayback-videoplaybackrequestbussender) for more.

### VideoPlaybackRequestBusSender Object

The `VideoPlaybackRequestBusSender` object holds functions you use to issue requests to the video playback component.

`Bool IsPlaying()`
While the video runs, returns `true`. Returns `false` whenever it's paused or stopped.

`Void Play()`
Plays the video. Where no video has been chosen, or one is mid-playback, the call has no effect.

`Void Pause()`
Pauses the video. Calling this on an already-paused video does nothing.

`Void Stop()`
Halts the video and stays on its final frame. On the next play it restarts at frame one. An already-stopped video is left as-is; a playing or paused one comes to a stop.

`Void EnableLooping(Bool)`
Governs whether, on hitting the end, the video automatically loops back to its start. Send `true` to switch looping on, `false` to switch it off. Looping starts off by default.

`Void SetPlaybackSpeed(Float)`
Governs the rate at which the video plays. As examples: **1.0** runs at normal pace, **0.5** at half, **2.0** at double, and onward.
Treat the speed value with care. Setting it too high can leave playback choppy.

### VideoPlaybackNotificationBusHandler Object

The `VideoPlaybackNotificationBusHandler` object surfaces callback functions to your Lua script that fire on events happening during video playback.

`Void OnPlaybackStarted()`
Fires the moment video playback gets under way.

`Void OnPlaybackPaused()`
Fires when video playback is paused. A video stop does not trigger it.

`Void OnPlaybackStopped()`
Fires when a user halts video playback. Should the video reach its end with looping off, this one won't fire.

`Void OnPlaybackFinished()`
Fires once all of the video's frames have run. A manual stop by the user won't trigger it. Where looping is on, it fires on each loop of the video.
