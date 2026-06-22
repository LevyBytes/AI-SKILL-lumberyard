# Reverting Changes To Emitter Attributes, Using The Gradient Editor, Importing Particle Libraries, Managing Particle Libraries ...

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Reverting Changes to Emitter Attributes; Using the Gradient Editor; Importing Particle Libraries; Managing Particle Libraries; Managing Particle Level of Detail \(LOD\); Saving Particle Libraries; Using Particle Libraries; Using Profiler for VRAM; Console Variables for Fog; Fog Systems; Best Practices for Volumetric Fog; Console Variables for Volumetric Fog; Setting Global \(Time of Day\) Volumetric Fog; Adding lighting and shadows.

## Reverting Changes to Emitter Attributes

### Reverting Changes to Emitter Attributes

Each emitter carries a set of attributes, or property types, sorted into categories for easier reading. You can reorder and rearrange those categories, and even fold several into a tabbed view.
+ To reorder a category, drag and drop it to where you want it. An orange highlight signals a valid docking spot.
+ To merge categories into tabs, drag one category onto another's title bar. If a category isn't expanded, the tabs stay collapsed until you click a category title bar.
+ To undo changes to the **Attributes** panel layout, click the menu on the title bar and pick **Reset to default**.

By default, emitter parameters sit at their attribute as a shared starting point. These default attributes carry a white text label. Once you move an attribute parameter off its default, the label shifts from white to orange.
+ To roll back the last change to an emitter attribute, click **Edit**, **Undo**. As an alternative, press **Ctrl+Z**.
+ To roll back every change to the attributes parameter, right-click the attribute name and pick **Reset to default**.

## Using the Gradient Editor

### Using the Gradient Editor

Reach for the **Gradient Editor** to lay color ranges onto an emitter and to set up extra subparameters.

**To use the Gradient Editor**

1. From Lumberyard Editor, open **Tools**, **Particle Editor**.

1. Within the **Libraries** panel, pick an emitter.

1. Within the **Attributes** panel, under **Particles**, expand **Color**.

1. Click the color swatch next to the **Strength Over Emitter Lifetime** or **Strength Over Particle Lifetime** parameter.

### Gradient Editor UI Options

These elements make up the **Gradient Editor**:
+ **Location** – Sets the location value range, from 0% – 100%.
+ **Color** – Brings up the **Color Picker**.
+ **Gradient box** – Lays down the gradient and alpha together.
+ Gradient viewport
  + Along the x-axis sits the gradient generator that drives the color change over the entire gradient.
  + Along the y-axis runs the 0 – 100% alpha of the gradient color.
+ **Default Library**, alpha curve – Supplies alpha curves you can use as a starting point.
+ **Default Library**, gradient – Supplies gradients you can use as a starting point.

### Working with Color Gradients

Pick a gradient from the **Default Library** and it appears alongside the alpha curve in the **Gradient Editor** viewport. With a gradient selected, you can do the following:

**To change the gradient color**
+ Click a triangle keyframe, then pick a new color out of the **Color Picker**.

**To add a color to the gradient**
+ A double-click on the X-axis drops a color keyframe. Whatever color sits in the color thumbnail then appears in the gradient viewport, and any edit you make to the gradient is mirrored there.

**To display the RGBA values**
+ Hover over the color keyframe.

**To delete a color keyframe**
+ Highlight the keyframe (an orange outline marks it) and hit **Delete**.

**To adjust the alpha curve**
+ Grab the circle (alpha keyframe) within the gradient viewport and drag it. Moving it upward (toward 100%) or downward (toward 0%) sets the alpha percentage; sliding it sideways reshapes the curve relative to its endpoints.

**To display the alpha curve context menu**
+ A right-click on the alpha curve keyframe brings up a menu with these choices: **Delete selected keys**, **Create flat or linear curves**, **Adjust the in-and-out tangent of the curve to be linear or flat**, **Add a created curve to the library or preset list**, and **Reset the curve to defaults**.

**To add an alpha key**
+ Double-click the curve inside the gradient viewport.

**To delete an alpha key**
+ Highlight the circle key, then hit **Delete**.

**To add a generated alpha curve to the preset list**
+ Press the **+** button.

**To add a generated gradient to the gradient preset list**
+ Use the **+** button.

**To delete a curve or gradient preset**
+ Bring up the context menu on the gradient or curve and choose **Remove**.

## Importing Particle Libraries

### Importing Particle Libraries

Particle effect data lives in an XML-based library file. You can bring a particle library into your game.

**To import a particle library**

1. Within the **Particle Editor**, open **File**, **Import**.

1. In the **Pick Particles** dialog box, choose a library to load. Pick **OK**. You can also click the drop-down arrow to reach the menu.

## Managing Particle Libraries

### Managing Particle Libraries

A particle library is an `.xml` asset that stores the data for all of the library's effects. Those `.xml` files live under the `\game_project_name\libs\particles` directory.

Adding and managing particle libraries happens through the **Particle Editor**. To rename a library asset, duplicate and rename a library from within the **Particle Editor**. Leave the base `.xml` file's name alone — changing it can damage the entities across your levels.

**Multiple selection**
Hold **Ctrl** or **Shift** to pick several emitters at once. They can come from different libraries. You can then do any of the following:
**Copy** – Copies the chosen item. Copy several items and they become children of whatever item you paste them onto.
**Delete** – Removes every selected emitter.
**Group** – Bundles the selected items that share a parent. Pick the emitters you want grouped and press **Ctrl+G**. As an alternative, right-click the chosen emitters and pick **Group**.
While several items are selected, any hot keys you use apply to all of them.

**Drag and drop**
Move emitters out of any library into a chosen one by dropping them on the library name. Within a single library, you can likewise drop an emitter onto a different parent.

**Search**
Enter a query in the **Libraries** panel search box and results appear right away. The arrow icon on the left recalls your previous search results.

**Level library (Deprecated)**
Updates to the level library have stopped. Even so, you can still bring in particle data stored in level files made with Lumberyard 1.8 or older. To do it, open a level, and inside the **Particle Editor** pick **File**, **Import Level Library**. The data lands in a project particle library beneath the `\game_project_name\libs\particles` directory.
After that, we recommend repointing every entity that referenced the level library emitters at this freshly made library.

**Topics**
+ Adding Particle Libraries
+ Importing Particle Libraries
+ Saving Particle Libraries
+ Using Particle Libraries

## Managing Particle Level of Detail \(LOD\)

### Managing Particle Level of Detail (LOD)

By distance from the camera, the Level of Detail (LOD) system blends a set of particle emitters together. The payoff: you can fall back on cheaper emitters in place of costly ones that eat computation and rendering time.

**To add an LOD for a particle emitter**

1. From Lumberyard Editor, open **Tools**, **Particle Editor**.

1. Inside the **Particle Editor**, over in the **Libraries** panel, right-click an emitter.

1. Choose **Add LOD**.

An LOD is a clone of the base particle emitter and shares the same settings. The LOD also reaches every parent or child particle emitter in the hierarchy under the chosen emitter.

### Level of Detail Panel

The **Level of Detail** panel shows up once you add an LOD. It displays the level of detail you picked from the **View** menu in the **Particle Editor**.

| Option | Description |
| --- | --- |
| Blend In | The seconds an LOD spends fading in. |
| Blend Out | The seconds an LOD spends fading out. |
| Overlap | The seconds during which both LODs remain on screen, before the old one fades out and the new one fades in. |
| + Add Level of Detail | Appends an LOD whose distance is placed 10 units past the farthest existing LOD. The LOD levels you add appear beneath + Add Level of Detail. |

### Hide or Display Options

Toggle the **Level of Detail** panel's visibility through **View**, **Hide Level of Detail** inside the **Particle Editor**.

| Option | Description |
| --- | --- |
| Hide Level of Detail | Hides the LOD panel when it's visible. |
| Show Level of Detail | Shows the LOD panel when it's hidden. |

### Manage LOD Options

To work through the LOD levels in the list, open the drop-down menu on the **Level of Detail** title bar.

| Option | Description |
| --- | --- |
| Add level | Tacks an LOD level onto the end of the list. |
| Arrange | Brings up the Arrange submenu: |
| Jump to first | Selects the list's first LOD level. Doing so also grabs the topmost particle emitter and pulls it into the Attributes panel. |
| Jump to last | Selects the list's last LOD level. Doing so likewise grabs the topmost particle emitter and brings it up in the Attributes panel. |
| Remove | Drops the chosen LOD level. |
| Remove All | Drops every LOD level for the related particle emitters. |
| Close | Shuts the Level of Detail panel. |

### LOD Level Panel

Every LOD level gets its own panel in the LOD level list. These panels lay out all the relevant info for each level.

**Note**
The base particle emitter shows when the camera distance falls below the top LOD level, which makes the base particle the starting LOD level.

| Option | Description |
| --- | --- |
| Top left check box | Turns the whole level on or off. |
| LOD distance value | Sets the camera distance where this LOD level switches on. At that distance the emitter fades in toward the new LOD level while the prior one fades away. |
| Top right button | Drops the matching LOD level. |
| Particle check box | Disables this level's particle emitter; while it's disabled nothing renders. Reach for it when you want certain emitters silenced per LOD level. |
| Particle name | Clicking a particle name loads that LOD level's emitter, for the selected particle emitter, into the Attributes panel — handy for swapping the LOD level emitter. A right-click on a particle name followed by Remove strips the particle out of the LOD level, and any of its child emitters go with it. |

## Saving Particle Libraries

### Saving Particle Libraries

You can store your particle library from within the **Particle Editor**.

**To save a particle library**
+ Within the **Particle Editor**, right-click the library name and pick **Save**. You can also press **Ctrl+S** to save every library currently loaded in the editor.

Your library now lands in the `\game_project_name\libs\particles` directory. You're free to nest libraries in any hierarchy under the `\libs\particles` directory.

## Using Particle Libraries

### Using Particle Libraries

The **Particle Editor** offers a context menu with the options below for managing your particle libraries. Right-click a library name to open the context menu.

| Option | Description |
| --- | --- |
| Add New | Add Particle – Puts a fresh emitter into the library; its default keyboard shortcut is Ctrl+N. **Add Folder** – Puts a fresh folder into the library; its default keyboard shortcut is **Ctrl+Alt+N**. |
| Save | Commits changes to the chosen library. Libraries land in the \game_project_name\libs\particles directory. |
| Duplicate | Copies the library and renames it. |
| Disable/Enable All | Turns every item in the library off or on. |
| Expand/Collapse All | Unfolds or folds every branch in the library. Clicking a library name collapses or expands that whole library, and its contents retain their own folded or unfolded state through it. |
| Remove | Takes the library off the library list. The library remains available on disk. |
| Reload | Loads the library again. |

The toolbar menu items and buttons below are available from the **Particle Editor** along with the **Libraries** panel.

| Option | Description |
| --- | --- |
| Add Particle | Inserts a particle effect, which by default nests as a child under whichever particle, folder, or library is selected. Type the particle name into the New Particle Name window. |
| Add Folder | Drops a directory into the library, giving you a place to organize your particle effects. |
| Add library | Adds a particle library. |
| Import | Opens the file browser so you can import the chosen particle libraries. |
| Import Level Library | Brings in particle data held in level files made in Lumberyard 1.8 or earlier. |
| Save All | Commits every modified particle library to disk. |
| Close | Shuts the Particle Editor. |
| Undo | Reverses the last change. |
| Redo | Reverses the last undo. |
| Copy | Copies all settings for the chosen item to the clipboard. |
| Paste | Pushes data from the clipboard onto the chosen item. |
| Duplicate | Copies the chosen particle effect. |
| Add LOD | Adds a level of detail (LOD) to the chosen emitter. |
| Rename | Renames the chosen item. |
| Delete | Removes the chosen item. |
| Reset to default | Returns all properties and parameters of the chosen item to their default values and states. |
| Edit Hotkeys | Opens the HotKey Configuration window so you can change keyboard shortcuts (hotkeys). |

## Using Profiler for VRAM

### Using Profiler for VRAM

****
A preview release, Profiler can change going forward.

The video memory profiler (VRAM profiler) helps you pinpoint which resources weigh most heavily on your game's runtime VRAM usage.

The VRAM profiler logs how much video memory a game consumes, including the count of memory allocations and deallocations over the capture. That last figure is handy for hunting down rendering performance bottlenecks.

That same memory usage data from the VRAM profiler also helps you establish the floor for your game's PC GPU (graphics processing unit) memory, or gauge whether a console or mobile device would run your game out of memory.

**Topics**
+ [Notes](#profiler-vram-limitations)
+ [Understanding the Captured Data](#profiler-vram-understanding-captured-data)
+ [Inspecting the Data](#profiler-vram-inspecting-the-data)

### Notes

These are the traits of the VRAM profiler:
+ The VRAM profiler offers neither a graph view nor a tree view.
+ `.csv` is the lone export format it supports. For steps on saving Profiler data to a `.csv` file, see [Exporting Data](profiler-using.md#profiler-exporting-data).
+ Because Lumberyard runs several memory pooling schemes, the VRAM actually allocated runs a little above what's reported.

### Understanding the Captured Data

Here's how your saved `.csv` file looks once opened in a spreadsheet application:

![[Captured data]]

The capture essentially holds two tables: an overview of memory allocation and usage (split between texture and buffer assets), plus a list of resources paired with the VRAM each one was allocated during the capture.

A breakdown of each heading follows.

**Category**
Names the allocation type:
+  **Texture** – Covers texture assets, dynamically generated textures, and frame buffers.
+  **Buffer** – Spans constant buffers, vertex and index buffers, plus the rest of the runtime buffers.

**Number of Allocations**
The count of allocation events logged. At the capture's start, every active allocation is reported to the profiler as the starting figure. Subsequent allocations or deallocations raise or lower that count.

**Memory Usage**
The total VRAM used, in bytes.

**Resource Name**
The allocated resource's name and full path. A name lacking a path generally signals a runtime engine resource.

**VRAM Allocation Size**
The allocation's size, in bytes.

### Inspecting the Data

The data lands unordered when you first open the spreadsheet. Sort it using a spreadsheet application:

![[Custom sort]]

To zero in fast on the biggest offending assets or runtime resources, sort **VRAM Allocation Size** in descending order, or **Resource Name** from A to Z:

![[VRAM sort descending]]

### Negative VRAM Allocation Sizes

A few fields can carry a negative **VRAM Allocation Size**, like the one below:

![[Negative VRAM allocation size]]

These telling entries mean a VRAM deallocation happened during the capture. A heavy run of deallocation entries over a brief window may point to a serious performance drop in your game. For better performance on every operating system, keep idle per-frame VRAM allocations and deallocations to a minimum.

### Why Some Textures Are Not Reported in the .csv File

Lots of allocations called `StreamingTexturePool`, or entries like `$TexturePool_9_0000000002C59248`, indicate the texture streaming system is running. Out of the box, that system places every texture across a mix of cached texture pools. What the VRAM profiler reports is the size of the active streaming pools, not the names of the actual texture assets. To get the names and sizes of the allocated, loaded textures, set `r_TexturesStreaming=0` in your system configuration file and run another capture. Doing so switches the texture streaming system off so the genuine texture allocation sizes are reported.

**Note**
Here it's wise to run two captures: one with `r_TexturesStreaming` on and one with it off. With texture streaming on, evicting textures and pulling in lower-resolution mipmap levels keeps your VRAM usage down. Memory reporting is more accurate with texture streaming on, but turning it off gives you a far clearer look at your worst-case memory usage.

## Console Variables for Fog

### Console Variables for Fog

Fog is governed by the console variables listed below. For more information, see [Using the Console Window](console-intro.md).

****

| Console Variable | Description |
| --- | --- |
| e_Fog | Toggles fog on and off. |
| e_FogVolumes | Enables local height/distance based fog volumes. |
| e_FogVolumesTiledInjection | Enables tiled fog volume density injection. |
| r_FogDepthTest | Enables per-pixel culling for deferred fog pass. Fog computations for all pixels closer than a given depth value will be skipped.  `0` = culling disabled.  > 0 = fixed linear world space culling depth  < 0 = optimal culling depth will be computed automatically based on camera direction and fog settings. |
| r_FogShadows | Enabled deferred volumetric fog shadows.  `0` = No shadows `1` = Standard resolution `2` = Reduced resolution. |
| r_FogShadowsMode | Raycasting mode for shadowed fog.  `0` = Brute force shadow map sampling `1` = Optimized shadow map sampling |
| r_FogShadowsWater | Enables volumetric fog shadows over water volumes. |

## Fog Systems

### Fog Systems

Two fog approaches ship with Lumberyard: a standard fog system and a voxel-based volumetric one. Picking between them is a matter of weighing performance against visual quality. The volumetric option looks better but costs more to run, whereas the standard system is extremely cheap to compute.

You can layer in convincing fog over water surfaces as well, along with volumetric fog shadows.

**Topics**
+ [Standard Fog](rendering-graphics-fog.md)
+ [Volumetric Fog](rendering-graphics-fog-volumetric.md)

## Best Practices for Volumetric Fog

### Best Practices for Volumetric Fog

Keep the recommendations below in mind when working with volumetric fog.
+ Attach a **[Fog Volume](component-fog-volume.md)** and a **[Box Shape](component-shapes.md)** component to the entity.
+ Set the `r_DeferredShadingTiled` console variable to a value greater than 0. The recommended value is `1` to `2`. This is required to use volumetric fog. For more information, see [Using the Console Window](console-intro.md).
+ Leave the **Ramp Start** and **Ramp End** parameters in the **Time of Day** editor at their defaults to head off performance trouble. For more information, see [Setting Global (Time of Day) Volumetric Fog](rendering-graphics-fog-volumetric-global.md).
+ Within the **Time of Day Editor**, pushing the **Range** parameter to large values can trigger fog flicker and light bleeding through walls.

Tune the `r_VolumetricFogTexDepth` console variable to dial that artifact back.
**Example**

By default `r_VolumetricFogTexDepth` sits at `32` and **Range** at `64`. Should you want a wider range like **Range**=`256` while holding the same visual quality, set `r_VolumetricFogTexDepth` to `64`.

For a **Range** of `1024`, set `r_VolumetricFogTexDepth` to `128`.

## Console Variables for Volumetric Fog

### Console Variables for Volumetric Fog

The console variables (CVARs) below are the ones you set to switch on volumetric fog effects. For more information, see [Using the Console Window](console-intro.md).

****

| Console Variable | Description | Values |
| --- | --- | --- |
| `e_VolumetricFog` | Toggles the **Volumetric Fog** component on or off. | `0` = Off  `1` = On |
| `r_VolumetricFogTexScale` | Sets the width and height of the internal volume texture. Screen resolution divided by this factor is applied to the width and height of the fog volume. | The minimum value should be `2`. |
| `r_VolumetricFogTexDepth` | Sets the depth for the internal volume texture. | This value should be multiples of 4, but less than 252. |
| `r_VolumetricFogReprojectionBlendFactor` | Sets the blending factor of the temporal reprojection filter. Higher values cause less flicker, but more ghosting. | 0 = Turn off temporal reprojection. |
| `r_VolumetricFogReprojectionMode` | Sets the mode of ghost reduction for the temporal re-projection filter. | `0` = Conservative mode. Ghost artifacts can appear when a light moves, but there is less flicker than in the advanced mode. `1` = Advanced mode. This mode has fewer ghost artifacts but slightly more flicker than the conservative mode. |
| `r_VolumetricFogSample` | Sets the number of sample points. | `0` = 1 sample point in a voxel. `1` = 2 sample points in a voxel. `2` = 4 sample points in a voxel. |
| `r_VolumetricFogShadow` | Sets the shadow sample count for each sample point. | `0` = 1 shadow sample per sample point. `1` = 2 shadow samples per sample point. `2` = 3 shadow samples per sample point. `3` = 4 shadow samples per sample point. |
| `r_VolumetricFogDownscaledSunShadow` | Replaces sun shadow maps with downscaled shadow maps or static shadow maps, if possible. This reduces the volumetric fog flicker for sun shadow. | `0` = Disabled. `1` = Replace first and second cascades with downscaled shadow maps. Others are replaced with a static shadow map, if possible. `2` = Replace first, second, and third cascades with downscaled shadow maps. Others are replaced with a static shadow map, if possible. |
| `r_VolumetricFogDownscaledSunShadowRatio` | Sets the downscale ratio for sun shadow maps. | `0` = 1/4 downscaled sun shadow maps. `1` = 1/8 downscaled sun shadow maps. `2` = 1/16 downscaled sun shadow maps. |
| `r_VolumetricFogMinimumLightBulbSize` | Sets the minimum size threshold for light attenuation bulb size for voxel-based volumetric fog.   Small bulb sizes can cause light flicker. | Specify a value between `0` to `2`.  Default value: ` 0.4` |

## Setting Global \(Time of Day\) Volumetric Fog

### Setting Global (Time of Day) Volumetric Fog

Global volumetric fog lets you mimic particles spread evenly along the ground that thin out exponentially the higher you go above sea level. It faithfully factors in time-of-day lighting as well as scattered sunlight rays, giving you halos around the sun.

The **Anisotropy** parameters govern how much sunlight scatters through the fog and in which direction. Push the **Anisotropy (atmosphere)** parameter near 0 for an even appearance right across the sky, and push the **Anisotropy (sun radial)** parameter near 1 to bloom a glow around the sun.

To produce assorted effects, the **Radial blend** parameters blend the **Anisotropy** parameters together. Sun radial scattering, for one, results when both **Radial blend mode** and **Radial blend factor** are set to `1`.

**To set global volumetric fog parameters**

1. From Lumberyard Editor, choose **Tools**, **Other**, **Time Of Day.**

1. Inside the **Parameters** pane, under **Volumetric fog**, tune the [Volumetric Fog Parameters](sky-tod-parameters.md#volumetric-fog-time-of-day-parameters) however you need.

1. Shut the **Time of Day** editor.

## Adding lighting and shadows

### Adding lighting and shadows

To handle global illumination and lighting, Lumberyard draws on physically-based lighting and shading models.

For details on the Light entity and the Environment Probe entity that drive environment lighting, see [Light Entities].

For details on the Time of Day Editor and how it reproduces the shifting light of the sun crossing the sky, see [Creating Time of Day Sky Effects](sky-tod-intro.md).

**Topics**
+ [Environment Lighting](enviro-lighting-intro.md)
+ [Environment Shadows](rendering-graphics-shadows-intro.md)
