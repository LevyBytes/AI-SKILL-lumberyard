# Painting Terrain Texture Layers, Terrain Faqs, Vegetation Texture Mapping, Creating Bodies Of Water ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Painting Terrain Texture Layers; Terrain FAQs; Vegetation Texture Mapping; Creating Bodies of water; Setting Ocean Parameters; Adding Water Puddles; Troubleshooting Lumberyard issues on Android; Debugging UI Canvases.

## Painting Terrain Texture Layers

### Painting Terrain Texture Layers

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

Painting terrain texture layers in Lumberyard draws on two pieces:
+ The first is a low-resolution texture carrying color data. Seen from a distance, it supplies the underlying color for the base terrain texture. Keep this texture under 512 x 512 pixels.
+ The second is a high-resolution material. Visible up close, it can carry several texture maps — diffuse, bump, specular, and so on. Set its diffuse map to white (255).

How far away low-resolution textures give way to higher-resolution ones is governed by the **DetailLayersViewDistRatio** parameter. To reach it, on the **Terrain** tab of the **Rollup Bar**, choose **Environment** and change the value as needed.

**To paint a terrain texture layer**

1. From Lumberyard Editor, pick **Game**, **Terrain**, **Paint Layers**.

1. On the **Terrain** tab of the **Rollup Bar**, choose **Layer Painter**.

1. Tune the terrain brush settings as needed.
**Radius**
Sets the brush size. Drag the slider to resize it, or use these keyboard shortcuts: **[** to grow the brush radius or **]** to shrink it.
**Color Opacity**
Sets how strongly the brush lays down the layer color. It's a spray brush whose color opacity value drives the opacity at the brush center, fading to transparent toward the edge. Lower values give a more translucent brush; higher values give a more opaque one. A value of **0** turns color opacity off. Drag the slider to set the opacity level, or use these keyboard shortcuts:
   + **Shift+[** lowers the opacity.
   + **Shift+]** raises the opacity.
These keyboard shortcuts let you change both parameters at once by the same amount:
   + **Shift+Ctrl+[** lowers both color opacity and detail intensity.
   + **Shift+Ctrl+]** raises both color opacity and detail intensity.
**Detail Intensity**
Sets how strongly the brush lays down the layer's detail texture. As with color opacity, the detail intensity value drives the intensity (opacity) at the brush center and fades to transparent at the edge. Lower values give a more translucent (less intense) texture; higher values give a more opaque one. A value of **0** turns detail intensity off. Drag the slider to set the intensity level, or use these keyboard shortcuts:
   + **Ctrl+[** lowers the intensity.
   + **Ctrl+]** raises the intensity.
These keyboard shortcuts let you change both parameters at once by the same amount:
   + **Shift+Ctrl+[** lowers both color opacity and detail intensity.
   + **Shift+Ctrl+]** raises both color opacity and detail intensity.
**Mask by Layer Altitude and Slope**
Restricts the material so it paints only between the layer **Altitude** and **Slope** parameters set below.
**Mask by**
Picks a layer to keep it from being painted over.

1. Tune the layer brush settings as needed.
**Brightness**
Changes the brightness of the material's base color. Choose the **Color** box to open the color picker and adjust your material's base color. Choose **Save Layer** when you're finished.
**Altitude**
Defines a minimum and maximum altitude mask for painting; the brush works only within those bounds.
**Slope (degrees)**
Defines a minimum and maximum slope mask for painting; the brush works only within those bounds.

## Terrain FAQs

### Terrain FAQs

Work through the troubleshooting pointers below to sort out problems with your Lumberyard terrains.

| Issue | Workaround or Fix |
| --- | --- |
| How can I center the terrain in world space? | A Lumberyard terrain is built from a texture, and texture coordinates (U,V) start at the texture's lower left corner. Since terrain rides on a terrain texture, the **Legacy Terrain** level component drops in with its lower left corner sitting at **X:** `0.0` and **Y:** `0.0` in world space. Terrain lands at **Z:** `32.0`, with an **Infinite Ocean** sitting beneath it at **Z:** `16.0` in world space. A handy side effect of this layout is that every entity in a level ends up at positive X and Y, while still letting you sink valleys and bodies of water into the terrain.   Lumberyard terrain isn't movable. If your project needs the terrain centered at zero in world space, you can strip out the **Legacy Terrain** level component and drop the **Infinite Ocean** from the **Terrain Editor**. Then import a terrain mesh authored in a third-party tool — just like any other `.fbx` mesh asset — and set it in the level as an entity at whatever world space position you want. |
| I expected to create a 2k world, but the **Terrain Editor** shows tiles that are sized 512 in a 2x2 grid. What does this mean? | Here, 512 counts the megatexels per tile, and it's the default resolution for brand-new Lumberyard levels. A 2x2 grid leaves you with four tiles total. Sum the megatexels across all of them and you reach 2k (2048 megatexels). To push your tiles to a higher resolution, see [Creating High Quality Terrain](terrain-high-quality.md). |
| What does the resolution (512x512, 1024x1024, 2048x2048) mean in terms of the 2k height and the 16k size of the megaterrain? | The heightmap stands apart from the megaterrain texture. The resolution shown in the **Export/Import Megaterrain Texture** dialog is that tile's color megatexel resolution. |
| What is the optimal resolution for imported splat maps? | Set your splat map resolutions to match the heightmap resolution. |
| Why does the visual quality get blurry after generating terrain textures? It seems that sectors start fetching mips at various resolutions, making it difficult to determine what it looks like. | Terrain textures in Lumberyard draw from a texture pool. Out of the box, it holds 64 textures at a time, each one 256x256. Keep in mind that a 16k x 16k texture is really 5461 separate textures. By default, Lumberyard simply doesn't keep enough textures resident at once to render a sharp image. Bump up the texture pool with the `e_TerrainTextureStreamingPoolItemsNum` console variable, whose ceiling is `4096`. Set this console variable in `level.cfg` or `project.cfg`, since the value has to be in place when the system loads — changes at runtime don't touch this console variable. For more, see [Using the Console Window](console-intro.md). |
| How are terrain layer materials applied to the terrain? What does the **detail repeat** property do? | If your terrain detail material is authored as a 2m patch and you then set the material's **TileU** and **TileV** to `0.5`, the terrain spans 2m. The shader derives UV coordinates from world space. The terrain shader is fed the x-y offset and scale for the texture UVs, then uses that to turn the world space coordinate into a UV coordinate. |

## Vegetation Texture Mapping

### Vegetation Texture Mapping

What vegetation looks like comes down to texture mapping. A tree pulls from two separate texture map sets — one for its leaves and branches, another for its trunk. Normal and specular maps can carry a gloss map in their alpha channel.

Which texture map applies depends on the kind of vegetation:

**Grass** – Diffuse map only

**Leaves and branches (trees or bushes)** – Diffuse, specular, normal, and opacity maps

**Tree trunks** – Diffuse, specular and normal maps

Where vegetation sits on a terrain texture layer keys off the vegetation object's pivot point. Larger vegetation objects can spill over onto other terrain texture layers. That's easiest to spot where two different materials meet, such as grass against mud.

## Creating Bodies of water

### Creating Bodies of water

You can build convincing oceans, lakes, rivers, waterfalls, and pools, complete with waves and ripples. Players and objects that touch the water surface set off waves and ripples too. Water draws its look from surface reflections and from how light plays off particles suspended below the surface — you need both for a genuine result.

For rendering bodies of water, Lumberyard provides three different shaders:
+ **[Water Shader](shader-ref-water.md)** – Oceans only
+ **[WaterVolume Shader](shader-ref-watervolume.md)** – Lakes, rivers, ponds, and every other water volume
+ **[Waterfall Shader](shader-ref-waterfall.md)** – Waterfalls only

Caustics are supported in Lumberyard as well. They're the optical patterns light makes as it refracts through a body of water, throwing light and dark shapes onto the bottom. True-to-life caustics also pick up the water ripples that players and other objects stir up at the surface.

**Note**
For caustics to show, your water volumes must sit at a height of 1 or more in the level.

**Topics**
+ [Preparing the Terrain](terrain-water-prepare-terrain.md)
+ [Setting Ocean Parameters](terrain-water-ocean.md)
+ [Creating Rivers](terrain-rivers-intro.md)
+ [Adding Waterfalls](terrain-water-waterfalls.md)
+ [Adding Water Puddles](terrain-water-puddles.md)
+ [Adding Fog Beneath Water](terrain-water-fog.md)
+ [Advanced Water Volume Parameters](terrain-water-params-ref.md)

## Setting Ocean Parameters

### Setting Ocean Parameters

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

Every new level you create comes with an ocean by default, waves and reflections included. That ocean runs on the [Water Shader](shader-ref-water.md). Its various properties and effects are yours to change.

**To set ocean parameters**

1. On the **Terrain** tab of the **Rollup Bar**, choose **Environment**.

1. Beneath **Ocean**, set these parameter values:
   + **Material** – Choose the (**...**) icon to reach Material Editor and pick your asset.
   + **Caustic depth** – Set how deep caustic effects stay visible.
   + **Caustic intensity** – Scale the caustic strength against the water surface normals.
   + **Caustic tiling** – Scale the caustic tiling against the water surface normals. You can scale caustics on their own, separate from the surface material, when strong tiled normals call for it, or the reverse.

## Adding Water Puddles

### Adding Water Puddles

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

For believable water puddles and water rifts, reach for non-tiling textures you can drop in as decals. A puddle could be made as a water volume, but decals are gentler on resources. For more on decals, see [Working with Decals](mat-maps-decal-intro.md).

So the puddle blends cleanly into the terrain, give it an alpha channel with a smooth gradient that fades into the ground and hides the seam.

**To add a water puddle**

1. From Lumberyard Editor, pick **Tools**, **Material Editor**.

1. In the Material Editor, pick a fitting material asset.

1. Beneath **Lighting Settings\Specular**, type **85,85,85**

1. Click in your level to drop the puddle.

1. On the **Objects** tab of the **Rollup Bar**, choose **Custom**, **GameVolume**.

1. Beneath **GameVolume Params**, choose **VolumeClass** and pick **WaterVolume**.

1. Click around the puddle to set its boundary points in your level. Double-click the final point to seal the enclosure.

## Troubleshooting Lumberyard issues on Android

### Troubleshooting Lumberyard issues on Android

Development inevitably hits snags, and being aware of the most common problems and their fixes can save you a lot of time. This topic gathers a knowledge base covering many of the difficulties people run into while building an Android project with Amazon Lumberyard. The aim here is to let you pinpoint your problem fast and clear it so you can return to work.

For guidance on authoring assets and tuning renderer settings to boost performance, see [Lumberyard Performance Tuning Guidelines for Mobile Devices](ios-android-performance-guidelines.md).

Everything covered in this section pertains to trouble you hit while building with the Lumberyard tools, or to plain errors thrown by the engine itself when running a project on a device. For broader guidance and steps on debugging your Lumberyard project for Android, consult the [Android Studio Debugger documentation].

When your question goes unanswered here, consider reaching out to the Lumberyard community through one of these channels:
+ [The Lumberyard forums]
+ [The unofficial Lumberyard Discord server]

**Topics**
+ [Black screen when launching on a device](#troubleshoot-android-black-screen)
+ [Maven repository warnings](#troubleshoot-maven-warnings)
+ [Debug release APKs](#troubleshoot-android-debug-release)

### Black screen when launching on a device

A black screen after launching a build usually points to either a map that failed to load or missing shaders. Work through the following to diagnose and clear it:
+ Examine the logs coming from `adb`. Engine log lines from Lumberyard carry the `LMBR` string, so you can narrow the `adb logcat` output down to just those. The command below, run in a Windows command prompt, pulls the current device logs:

```
  adb logcat -s LMBR
  ```

For details on `adb logcat` and on improving filtering and which messages show up, see the [official Android logcat command-line tool documentation].
+ Confirm that a map actually loads when the application starts by going through these steps:

1. Open the file `lumberyard_install_dir/dev/project-name/autoexec.cfg` in a text editor.

1. Look in the file for a `map` command. If it is missing or names the wrong map, add the line below or correct the `map` value:

```
     map level-to-load
     ```
+ Verify that the device is permitted to reach the shader compiler. Run through these steps to confirm your configuration has everything correctly enabled:

1.  When the Shader Compiler sits on a remote host, confirm inbound traffic to the shader compiler's port on that host is permitted. That port defaults to **61453**. For complete details on configuring a connection to a remote shader compiler, see [Remote Shader Compiler](mat-shaders-custom-dev-remote-compiler.md).

1.  When the Shader Compiler runs on the same machine that the Android device connects to, confirm port forwarding is configured to route traffic to the host from the device. The Shader Compiler's port defaults to **61453**. Set up device port forwarding by running the command below in a Windows command prompt.

```
     adb reverse tcp:shader-compiler-port tcp:shader-compiler-port
     ```

1.  Shut down the Shader Compiler, remove any assets it produced, and start it again. On Android, the Shader Compiler places its assets in `lumberyard_install_dir\dev\Cache\project-name\es3\user\cache\shaders`.

1. Remove the application from your device, rebuild, and re-deploy.

For the complete walkthrough of wiring a connection from your device to the Shader Compiler, see [Connect to the Shader Compiler](android-build-deploy.md#running-the-shader-compiler-for-android) or [Serving assets over the Virtual File System (VFS)](android-configure-project.md#android-vfs).

### Maven repository warnings

During a Lumberyard build or configure, warnings resembling the following may show up.

```
[WARN] Failed to connect to the Google Maven repository.  Access to Google's main Maven repository may be incomplete.
[WARN] Failed to connect to the Google Maven repository.  Access to Google's main Maven repository may be incomplete.
```

Under the hood, `lmbr_waf` calls the Android build tools, which run on the Gradle build system. Gradle fetches current libraries and performs some version dependency checks by drawing information from Google's Maven repositories. The warnings are not fatal and should not block a build, but updating the Gradle version of the Android Studio project that `lmbr_waf configure` generates will clear them.

**To remove Maven repository errors**

1.  Bring the project at `lumberyard_install_dir/dev/Solutions/LumberyardAndroidSDK` into Android Studio. See [Import a Gradle project to Android Studio].

1.  Let the project finish loading and the first Gradle configure complete.

1.  Somewhere during configuration, Android Studio surfaces a popup notification saying the Gradle plugin is ready to update. Choose **update** in it.
![[A popup notification from Android Studio. The blue text at the far right, "update", is a call to action for the user to select.]]

1.  A second dialog box then opens, telling you which version it will update to and offering to show release notes. Choose the **Update** button in that dialog to update the Gradle plugin and clear the build warnings.

**Note**
Should you ever regenerate the Android Studio project, you will have to repeat these steps. So long as the project stays intact, running `lmbr_waf configure` is safe and needs no further changes.

### Debug release APKs

When you build for release, the debugging symbols get stripped out of the final executable. Whether you are diagnosing problems before release or chasing something a user reported in your Google Play Store release, the fix is identical. Android keys off special metadata attached to the APK to decide whether the Android debugger may connect to a release binary.

That behavior is governed through the Gradle build system. Refer to the Android Studio documentation on [enabling debugging] for build variants, plus [debugging pre-build APKs]. That documentation lays out the full instructions for pairing debug symbols from earlier builds with release APKs.

## Debugging UI Canvases

### Debugging UI Canvases

The console commands and console variables below surface debug information about the UI while your game runs.

[ui_DisplayCanvasData](#ui-editor-debugging-ui-canvases-display-canvas-data)

[ui_DisplayDrawCallData](#ui-editor-debugging-ui-canvases-display-draw-call-data)

[ui_DisplayElemBounds](#ui-editor-debugging-ui-canvases-display-elem-bounds)

[ui_DisplayTextureData](#ui-editor-debugging-ui-canvases-display-texture-data)

[ui_ReportDrawCalls](#ui-editor-debugging-ui-canvases-report-draw-calls)

### ui_DisplayCanvasData

Reports canvas data for canvases that are enabled or loaded.

| Value | Description |
| --- | --- |
| 0 | Off. |
| 1 | Prints one line of info per loaded canvas. |
| 2 | Prints info only for enabled canvases. |

The example below reports data for five loaded UI canvases.

Each column is explained in the following table.

| **Column** | **Description** |
| --- | --- |
| NN | Where this canvas sits in the list, which runs in draw order. |
| Name | The canvas's leaf name. |
| En | Whether it's turned on. |
| Po | Whether it accepts positional inputs (mouse input, for example). |
| Na | Whether navigation is switched on for it. |
| DO | The draw order, which sorts the list of loaded canvases. |
| nElem | How many UI elements the canvas holds. |
| nEnab | How many enabled UI elements the canvas holds. An element under a disabled parent isn't counted. |
| nRend | How many enabled renderable elements the canvas holds (the count of images, text, and particle effects being drawn). |
| nRCtrl | How many enabled "render control" elements the canvas holds (masks and faders). |
| nImg | How many enabled UI elements carry UiImageComponents. |
| nText | How many enabled UI elements carry UiTextComponents. |
| nMask | How many enabled UI elements carry UiMaskComponents. |
| nFadr | How many enabled UI elements carry UiFaderComponents. |
| nIntr | How many enabled UI elements carry interactable components (Button, Slider, TextInput, and so on). |
| nUpdt | How many enabled UI elements carry components that listen for updates (that is, ones that might act every frame). |
| ActiveInt | The name of this canvas's active interactable, if there is one. |
| HoverInt | The name of this canvas's current hover interactable, if there is one. |

### ui_DisplayDrawCallData

Reports how many draw calls go into rendering UI canvases. It's handy for performance tuning and debugging.

| Value | Description |
| --- | --- |
| 0 | Hides the display. |
| 1 | Shows the display. |

The example data below shows draw call info for four UI canvases.

Each column is explained in the following table.

| Column | Description |
| --- | --- |
| NN | The canvas's position in the list, ordered the way they're drawn. |
| Name | Its leaf canvas name. |
| nDraw | How many draw calls there are. |
| nPrim | How many primitives there are (images and text strings, for example). |
| nTris | How many triangles the UI renders. |
| nMask | How many mask render nodes sit in the render graph. |
| nRTs | How many render target render nodes sit in the render graph. |
| nUTex | How many unique textures the canvas renders this frame. |
| XMask | How many draw calls come from masks.  A single mask can add as many as four extra draw calls. |
| XRT | How many draw calls come from render targets. |
| XBlnd | How many draw calls come from a blend mode change. |
| XSrgb | How many draw calls come from a change in Srgb write. This appears only for render targets (playing video, for example). |
| XMaxV | How many draw calls come from a render node needing more than 65536 vertices or 16384 quads. This is rare. It would take more than 16000 characters of text, for instance, to register a value. |
| XTex | How many draw calls happen once the shader's 16-texture maximum is reached. Cut these down with a texture atlas. For more, see [Using Texture Atlases](ui-editor-texture-atlases.md). |

### ui_DisplayElemBounds

This console command lays an overlay on the screen showing the rectangles of elements. Out of the box it draws the rectangular bounds of every UI element on each enabled UI canvas.

When several UI canvases are enabled and you'd rather see the bounds for just one, use the `ui_DisplayElemBoundsCanvasIndex` console variable. Set `ui_DisplayElemBoundsCanvasIndex` to the index of the canvas whose bounds you want shown. To look up the index of an enabled canvas, run `ui_DisplayCanvasData 2`.

The example below shows the rectangular bounds of nested scrollboxes.

### ui_DisplayTextureData

Shows which textures the UI is using.

The readout lists the dimensions, data size, texture format, and pathname of every texture the UI system touches in the current frame. Textures are ordered from largest to smallest by memory usage.

The example below shows data for 13 unique textures in the current frame.

### ui_ReportDrawCalls

Writes a draw-call report to a log file.

The command's output names where the log file lives, as the example below shows.

That log file is written to `lumberyard_version\dev\Cache\project_name\pc\user\log\LyShine\drawcallreport.txt`.

The log file enumerates every draw call for each enabled canvas. It can help you figure out how to bring the draw-call count down.

For more, see [Using Texture Atlases to Reduce UI Draw Calls](ui-editor-texture-atlases-using-texture-atlases-to-reduce-ui-draw-calls.md).

## See also

- [Water Volume](water-volume.md)
