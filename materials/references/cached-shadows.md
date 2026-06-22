# Cached Shadows, Environment Shadows, Voxel Based Global Illumination Svogi, Graphics And Rendering In Lumberyard ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Cached Shadows; Environment Shadows; Voxel\-based Global Illumination \(SVOGI\); Graphics and Rendering in Lumberyard; Render Synchronous; VR TV Room Level; Environment Nodes; Find Sub\-Material; Material Nodes; Procedural Material Nodes; Rendering Nodes.

## Cached Shadows

### Cached Shadows

Caching shadows is a solid optimization: it trims the count of shadow drawcalls while extending how far shadows can be cast and received.

Past a cascade number you define, Lumberyard renders the cascades that follow and holds them in memory. After a cached cascade is set up, no further draw calls are spent keeping it current. That makes long-range distant shadows possible at virtually no performance cost.

Bear in mind that cached shadows are heavy on memory; the default setup eats roughly 130 MB of video memory.

On top of that, make sure every shader has compiled before you kick off an update — otherwise some objects might not make it into the cached shadow maps.

### Placement and Update

By default, the cached shadow cascades stay centered on the rendering camera, recentering and refreshing on their own whenever the camera nears a cascade's edge.

To take that automatic placement into your own hands, use the **Recompute Static Shadows** Script Canvas node, which accepts the world-space **Min** and **Max** positions bounding the first cached cascade. The bounding boxes for the later cached cascades are scaled copies of the ones before them, governed by the **NextCascadeScale** input multiplier. Firing the **Trigger** input refreshes every cached shadow cascade.

**Note**
So you stay aware of it, the console prints a warning every time a cached shadow cascade refreshes.

### Dynamic Distance Shadows

Static objects are a fine fit for cached shadows, but a moving dynamic object won't have its shadow refreshed as it goes. The workaround is to pull chosen dynamic objects out of the cache and render them into the standard cascades instead. Turning this on for a handful of entities usually carries little performance overhead.

**To enable dynamic distance shadows for an object**
+ Tick the **DynamicDistanceShadows** check box on the entity.

### Console Variables

With Lumberyard placing shadows automatically, the resolution you choose together with the target world-space pixel density — derived from the rough logarithmic split scheme — fixes how much world space each shadow cascade spans. Drop the resolution and each cascade's shadowed range shrinks while shadow quality holds.

Place shadows yourself, however, and the resolution is spread evenly over the cascade. So at the same world-space coverage, a lower resolution buys you lower shadow quality.

Reach for the console variables below to manage cached shadows, including dialing in the placement and resolution of individual cached shadow cascades.
+ **r_ShadowsCache** – Caches every sun shadow cascade beyond the given value. 0 = no cached cascades, 1 = cache first cascade and up, 2 = cache second cascade and up.
+ **r_ShadowsCacheResolutions** – How much resolution the cached cascades carry.
+ **r_ShadowsCacheFormat** – Which format the cached shadow maps are stored in: 0 = D32: 32 bit float, 1 = D16: 16 bit integer.
+ **e_ShadowsCacheUpdate** – Kicks off refreshes of the cached shadow maps: 0 = no update, 1 = one update, 2 = continuous updates.
+ **e_ShadowsCacheObjectLod** – Which level of detail (LOD) objects get rendered at when they go into the cached shadow maps.
+ **e_ShadowsCascadesDebug** – Switches the debug view mode on. 0 = disable, 1 = enable.
+ **e_DynamicDistanceShadows** – Flips support for letting chosen objects throw dynamic shadows.

## Environment Shadows

### Environment Shadows

Every light source in Lumberyard can cast shadows, and those shadows land on all deferred geometry and most forward-rendered geometry too. Shadows are produced with traditional shadow mapping. The lights can be directional — the sun and moon, say — or come from point and area light sources.

Since generating shadows is heavy on resources, Lumberyard provides these ways to ease the load:
+ You can dictate how aggressively Lumberyard caches shadows and halts the dynamic updating of the most distant cascaded sun shadows.
+ You can have point and area light sources refresh on an interval, every other frame for instance.
+ You can turn on the **r_MergeShadowDrawcalls** console variable to fuse submaterials while generating shadows, which cuts the drawcall count.

**Topics**
+ [Cached Shadows](rendering-graphics-shadows-cached.md)
+ [Object Shadows](rendering-graphics-shadows-object.md)
+ [Shadow Proxies](rendering_graphics_shadows_proxies.md)
+ [Using CVARs to Configure Terrain and Cascade Shadow Maps](rendering-graphics-shadows-cvars.md)

## Voxel\-based Global Illumination \(SVOGI\)

### Voxel-based Global Illumination (SVOGI)

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Sparse voxel octree global illumination (SVOGI) — voxel GI for short — is a global illumination approach built on voxel ray tracing. There's no prebaking and no hand-placing of bounce lights or light volumes involved. Treat it as experimental, and expect it to be memory hungry.

These are the effects voxel GI delivers:
+ Dynamic indirect light bounce off static objects and a good many dynamic ones.
+ Large-scale ambient occlusion (AO) plus indirect shadows from static objects such as brushes, terrain, and vegetation.

Each frame, thousands of rays travel through voxels and shadow maps to collect occlusion and indirectional lighting.

![[Example global illumination enabled and disabled.]]

Before you can use this feature, [enable](gems-system-using-project-configurator.md) the SVOGI gem on your project.

SVOGI also has to be enabled on a per-level basis.

**To enable SVOGI for your level**

1. From Lumberyard Editor, choose **Edit**, **Editor Settings**, **Global Preferences**.

1. Inside the **Preferences** window, under **Experimental Features**, pick **Lighting**.

1. Over in the right pane, under **Options**, tick the **Total Illumination** check box.

1. Click **OK**.

### Integration Modes

Voxel GI can be applied through more than one mode.

**Mode 0**
Under mode 0, only opacity gets voxelized. Bounced light is read straight from shadow maps — extended to reflective shadow maps — and no compute shaders come into play.
Mode 0 brings these upsides:
+ Its GPU memory footprint stays tiny, around ~16 MB.
+ The indirect lighting is fully dynamic, so even a moving sun costs you nothing in speed.
+ Indirect lighting can be bounced by dynamic objects.
Mode 0 carries these downsides:
+ The indirect lighting may turn out noisier and lower in quality, particularly where small point lights are concerned.
+ A single bounce is all you get.
+ GI here is limited to diffuse only.
+ For specular highlights, you'll have to fall back on environment probes.

**Modes 1, 2**
Under modes 1 and 2, albedo, normals, and several radiance layers are voxelized alongside opacity. Direct lighting is injected into the voxelization as well, where it spreads through the voxelization and is then sampled in the ray-tracing pass.
Modes 1 and 2 bring these upsides:
+ Several bounces are supported under both. A semi-static light source comes with multibounce support, while a fully dynamic one gets single-bounce support.
+ Traced speculars are available in mode 2.
+ The indirect lighting they yield is higher in quality and smoother.
Modes 1 and 2 carry these downsides:
+ Their GPU memory demand is heavier, at 64 MB or more.
+ A large semi-static multibounce light isn't free to move around, though a moving sun tends to be fine.
+ GI can be received by dynamic objects, but they can't contribute to it.
Should you get a message that the display driver stopped responding and recovered, give this [workaround from Microsoft] a try.

### Voxel GI Parameters

Every parameter here applies globally to a whole level. Ordinary ambient lights are your tool for modulating or tinting indirect light intensity in specific spots.

For global illumination, the sun, the seven biggest static lights in the scene, and the eight dynamic lights nearest the camera are what get used.

**To enable voxel global illumination**

1. From Lumberyard Editor, choose **Tools**, **Terrain Tool**, **Environment**.

1. Within the **Environment** panel, under **Total_Illumination_v2**, tune the following settings however you need.
****
[[See the AWS documentation website for more details]]

1. (Optional) Apply the **Voxel Coverage** advanced parameter on a per-material basis:

1. Click **Tools**, **Material Editor**.

1. Pick your material.

1. Under **Advanced**, change the **Voxel Coverage** parameter to govern how transparent each material's voxels are and to hand-correct overoccluded spots. Its default is 1.
**Note**
This parameter only does anything while voxel global illumination is turned on.

### Debugging

To help track down voxel GI problems, these console variables come in handy:
+ `r_ShowRenderTarget svo_fin` – Displays the output of the voxel GI system.
+ `r_profiler 1 | 2` – Retrieves GPU profiling information.
+ `svoToggleShowVoxels` – Shows voxellation of the scene, which shows which voxels are on CPU memory and which are on GPU memory.
+ `svoReset` – Performs hard reset of the system and recomputes all values.

**Important**
Steer clear of the `e_svoTI_*` console variables (such as `e_svoTI_IntegrationMode`) for setting up the voxel GI system. Whatever you change for them in the configuration file gets clobbered by the per-level environment settings file. Configure your settings in the [**Total Illumination**](#rendering-graphics-svogi-params) pane within Lumberyard Editor instead.

### Current Limits

The voxel GI system comes with these limitations:
+  Rather than spotting light edits on its own, the GI code keeps refreshing nonstop to pick up lighting changes. That can leave a lag between a light changing and the GI catching up.
+ Proper casting of large-scale ambient occlusion and indirect shadows happens only from static geometry.
+ On certain forward-rendering components — particles or water, say — voxel GI simply doesn't work.
+ You might spot artifacts such as ghosting, aliasing, light leaking, and noise.
+ Occlusion and secondary shadows aren't cast by procedural or merged vegetation.
+ Move a camera somewhere new and occlusion can take a few seconds to settle in.
+ Correct bounced light comes only from objects and materials that have shadow map casting turned on.
+ Where dynamic objects are concerned, indirect light bounce works only close to voxelized static geometry.
+ Expect bounce light to lag by a frame or two.
+ Turning on the `r_Supersampling=2` console variable can hurt how the voxel GI looks. Halving the **LowSpecMode** value brings the look back. **Temporal AA** through `r_AntialiasingMode 2/3` behaves properly too.

## Graphics and Rendering in Lumberyard

### Graphics and Rendering in Lumberyard

### Working with graphics and rendering in Lumberyard

Get to know how Amazon Lumberyard's graphics and rendering features work. Across this documentation you'll find coverage of shaders, materials, lighting and shadows, and post-processing effects in your Lumberyard game.

**In this section:**

| Topic area | Description |
| --- | --- |
| [Shaders and materials](mat-intro.md) | Learn how to use shaders and materials to create realistic looking entities and scenes, and how to customize the look-and-feel of the graphics in your Lumberyard game. |
| [Lighting and shadows](rendering-graphics-lighting-intro.md) | Learn how to add lighting and shadowing effects to your Lumberyard game. |
| [Screen and post-processing effects](rendering-graphics-screen-effects-intro.md) | Learn how to add camera- and fog-based effects to your Lumberyard game, as well as anti-aliasing for improved visual output quality. |

## Render Synchronous

### Render Synchronous

Rebuilds the texture maps for every procedural material carrying pending parameter changes. Because that work runs synchronously, the textures are ready by the moment the node finishes. As a rule, pick this node where frame rate isn't a worry and you'd rather skip the added complexity of the **[Render Asynchronous](render-asynchronous-node.md)** node.

**Note**
Should the **Set Input <Type>** nodes leave a procedural material untouched — meaning it has no pending parameter changes — the **Render Synchronous** node passes over that material.

**Contents**
+ [Inputs](#render-synchronous-node-input)
+ [Outputs](#render-synchronous-node-output)

![[RenderSynchronousNode generates the texture map for all materials with parameter changes.]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## VR TV Room Level

### VR TV Room Level

As a demonstration, the VR TV Room level is a simple VR level configured to play 2D video, 3D video, and 360 video on a VR device. Inside it you'll find these pieces:
+ 2D video
+ 3D video
+ `Input Configurator` entity – Kicks off an input event when the trigger button is pressed.
+ `VideoPlayback_Toggle` entity – Holds a **[Script Canvas](component-script-canvas.md)** component that waits for the input event and then flips visibility.
+ `Screen_Toggle_Sphere` entity – Holds a Lua script that makes the 3D video sphere trail the VR camera.

To learn how to install the project that ships the VR TV Room level, refer to [Virtual Reality Samples Project](sample-project-virtual-reality.md).

### Using Components in the VR TV Room Level

With the **[Video Playback](component-videoplayback.md)** component, you can map a diffuse texture onto whichever video you choose. From there, the material built on that diffuse texture can be applied to any mesh.

![[Video Playback and Script Canvas components for the VR TV Room level.]]

The **Script Canvas** component and its graph let you put playback into loop mode and have it begin the moment the level starts.

![[Example Script Canvas graph for the VR TV Room level.]]

### Cycling Through Video Playback Options

Here the TV Room level walks you through rotating between video playback options. Pulling the trigger button during play steps the television through 2D video, 3D video, 360 video, and an off state. Lumberyard pulls this off with four entities — one per playback option — and you toggle each entity's visibility to mirror what plays on the level's television.

A single static mesh produced both the 2D and the 3D videos, differing only in material. The 360 video came about by fixing a sphere to a camera and giving it a 3D video material.

## Environment Nodes

### Environment Nodes

Within **Script Canvas**, environment nodes let you set up sky elements — sun position, moon position, the skybox material, and so on — giving you fine-grained control over each one individually.

A few environment nodes (**[Set Sun Latitude](set-sun-latitude-node.md)**, for one) carry a **Force Update** parameter that's useful when you want an abrupt shift in how the sky looks. Normally time advances slowly and the sky changes only gradually, so to save performance Lumberyard refreshes just a slice of the sky each frame. Players rarely catch that optimization while the sky drifts gently. A sudden, large change is a different story — players may spot odd artifacts. Setting **Force Update** to `True` sidesteps this by redrawing the whole sky in one frame.

For high-level, automatic control over how the sky's appearance updates, lean on the time of day system. See [Adding Sky Effects](sky-intro.md) and [Time of Day Nodes](script-canvas-time-of-day-nodes.md) for more.

**Topics**
+ [Get Moon Latitude](get-moon-latitude-node.md)
+ [Get Moon Longitude](get-moon-longitude-node.md)
+ [Get Sun Latitude](get-sun-latitude-node.md)
+ [Get Sun Longitude](get-sun-longitude-node.md)
+ [Get Wind Direction](get-wind-direction-node.md)
+ [Set Moon Latitude](set-moon-latitude-node.md)
+ [Set Moon Longitude](set-moon-longitude-node.md)
+ [Set Skybox Angle](set-sky-box-angle.md)
+ [Set Skybox Material](set-sky-box-material.md)
+ [Set Skybox Stretch](set-sky-box-stretch.md)
+ [Set Sun Latitude](set-sun-latitude-node.md)
+ [Set Sun Longitude](set-sun-longitude-node.md)
+ [Set Wind Direction](set-wind-direction-node.md)

## Find Sub\-Material

### Find Sub-Material

Locates and returns the submaterial that matches the given name and submaterial ID.

Lumberyard supports two kinds of material asset:
+ Materials – A simple single item standing for one material.
+ Multimaterials – A material holding several submaterials within it.

Reach for the **Find Sub-Material** node when you need a submaterial tucked inside a multimaterial. To get at it, supply the multimaterial's name plus the ID of one of its submaterials. Material IDs run across the count of available submaterials — so a multimaterial with five submaterials lets you pass anything from `1` to`5`.

When you're after a single material instead, use the **[Find by Name](material-find-by-name-node.md)** node.

**Contents**
+ [Inputs](#script-canvas-find-sub-material-node-input)
+ [Outputs](#script-canvas-find-sub-material-node-output)

![[findsubmaterial, findsubmaterial, findsubmaterialnode, findchildmaterial]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Fires the node. |
| Material Name | String | Path name of the material you're after, which has to be a multimaterial. See [Finding the Material Name](finding-materials-by-name.md) for more. |
| Material ID | Number | The submaterial's ID within the multimaterial. Numbering begins at 1. |
| Should Load | Boolean | When true, loads the submaterial if it isn't already on hand. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires once the node wraps up. |
| Material | Material | The submaterial located. Hands back Invalid when no submaterial turns up. |

## Material Nodes

### Material Nodes

The **Script Canvas** editor gives you two routes for working with materials. The first route, covered here, reaches and edits a material directly, so every entity that the material is assigned to is affected. Loading materials, reading or writing their parameters, and assigning a material to entities all fall under this route. Because the edit happens on the material itself, each entity sharing that material reflects the change.

The second route lets the **Script Canvas** editor adjust a material on just one entity. See [Material Owner Nodes](material-owner-nodes.md) for that approach.

**Topics**
+ [Clone](material-clone-node.md)
+ [Find by Name](material-find-by-name-node.md)
+ [Find Sub-Material](script-canvas-find-sub-material-node.md)
+ [Get Param Color](material-get-param-color-node.md)
+ [Get Param Number](material-get-param-number-node.md)
+ [Get Param Vector3](material-get-vector3-param-node.md)
+ [Get Param Vector4](script-canvas-material-get-vector4-param-node.md)
+ [Load by Name](material-load-by-name-node.md)
+ [Set Param Color](script-canvas-material-set-param-color-node.md)
+ [Set Param Number](script-canvas-material-set-param-number-node.md)
+ [Set Param Vector3](script-canvas-material-set-param-vector3-node.md)
+ [Set Param Vector4](script-canvas-material-set-param-vector4-node.md)

## Procedural Material Nodes

### Procedural Material Nodes

For procedurally-generated materials, Lumberyard works with [Allegorithmic Substance]. A procedural material is one whose textures you can alter while the game runs.

Author procedural materials in the Allegorithmic Substance Designer, then bring them into Lumberyard Editor. From there, either the **Script Canvas** editor or Lua can tweak the procedural material's textures at runtime.

The feature depends on the Allegorithmic Substance gem being enabled. See [Add modular features and assets with Gems](gems-system-gems.md) for details.

For further reading, see [Working with Substances](mat-substances.md) and [Lumberyard Substance Integration].

**To work with procedural materials in scripts**

1. **Reference the procedural material file**

Point at the procedural material using the **[Find by Name](find-by-name-procedural-material-node.md)** node or the **[Find by Name and Index](find-by-name-and-index-node.md)** node.

1. **Modify the parameter values for the procedural material**

Adjust the procedural material's parameter values through the **Set Input <Type>** nodes. Whatever you enter in those nodes drives the parameters that refresh the procedural material's textures. Several procedural materials can have their parameters changed within one frame.
**Note**
*Input parameters* are the ones you change on the procedural material. Look them up for a given material in the **Substance Editor**. As an example, the `brickWall_04` sample procedural material exposes input parameters like **Age**, **Mortar**, and **Depth**.
To change these input parameters at runtime, hand the parameter name and value to a node such as **[Set Input Number](set-input-number-node.md)**.

1. **Render the procedural materials**

After dialing in the changes you want, refresh the procedural material's texture with the **[Render Asynchronous](render-asynchronous-node.md)** node or the **[Render Synchronous](render-synchronous-node.md)** node. A render node covers every procedural material whose parameters changed, so call one no more than once per frame.

**Example**
Bundled with the Allegorithmic Substance gem is a sample procedural material called `brickWall_04`. Import it into Lumberyard and write a script that gradually shifts the **Age** and **Mortar** input parameter values so the wall looks like it is eroding over time.

The example script below produces that effect.

1. The **Find by Name and Index** node (1) pulls the `brickWall_04` procedural material and routes it to all of the **Set Input Number** nodes (3, 4, 6, 7).

1. Across four seconds, the **Duration** node (2) drives the aging through its **Out** pin, fired each frame, then signals completion on its **Done** pin.

1. Over those four seconds, the first **Set Input Number** node (3) ramps the **Age** parameter from `0` to `0.5`.

1. Over those four seconds, the second **Set Input Number** node (4) ramps the **Mortar** parameter from `0` to `1`.

1. The **Render Asynchronous** node (5) pushes these edits into the procedural material's textures.

1. On the **Duration** node (2), the **Done** pin kicks off one final update carrying the closing **Age** value of `0.5` (node 6) and the **Mortar** value of `1.0` (node 7).

1. With its **Force** parameter switched on, the **Render Asynchronous** node (8) pushes these edits into the procedural material's textures.
**Note**
Steps 6 and 7 aren't always needed; they simply show how the **Render Asynchronous** node's **Force** parameter can guarantee a final update lands. For more, see **[Render Asynchronous](render-asynchronous-node.md)**.

**Topics**
+ [Find by Name](find-by-name-procedural-material-node.md)
+ [Find by Name and Index](find-by-name-and-index-node.md)
+ [Get Input Color](get-input-color-node.md)
+ [Get Input Number](get-input-number-node.md)
+ [Get Input String](get-input-string-node.md)
+ [Get Input Vector2](get-input-vector2-node.md)
+ [Get Input Vector3](get-input-vector3-node.md)
+ [Get Input Vector4](get-input-vector4-node.md)
+ [On Render Finished](on-render-finished-node.md)
+ [Render Asynchronous](render-asynchronous-node.md)
+ [Render Synchronous](render-synchronous-node.md)
+ [Set Input Color](set-input-color-node.md)
+ [Set Input Number](set-input-number-node.md)
+ [Set Input String](set-input-string-node.md)
+ [Set Input Vector2](set-input-vector2-node.md)
+ [Set Input Vector3](set-input-vector3-node.md)
+ [Set Input Vector4](set-input-vector4-node.md)

## Rendering Nodes

### Rendering Nodes

The **Rendering** nodes below are available in the **Script Canvas** editor.

**Topics**
+ [Environment Nodes](script-canvas-environment-nodes.md)
+ [Material Nodes](script-canvas-materials-nodes.md)
+ [Material Owner Nodes](material-owner-nodes.md)
+ [Post Effects Nodes](script-canvas-post-effects-nodes.md)
+ [Procedural Material Nodes](script-canvas-procedural-material-nodes.md)
+ [Shadow Nodes](script-canvas-shadow-scripting-nodes.md)
+ [Time of Day Nodes](script-canvas-time-of-day-nodes.md)
+ [Material Variables](script-canvas-variable-material-node.md)
+ [Finding the Material Name](finding-materials-by-name.md)
+ [Finding the Material Parameter Name](material-param-names.md)
+ [Finding the Texture Name](finding-texture-by-names.md)
