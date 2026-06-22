# Placing Ui Canvases In The 3D World, Using Texture Atlases To Reduce Ui Draw Calls, Configuring Font Rendering Quality, Using Automerged Wind Bending Effects ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Placing UI Canvases in the 3D World; Using Texture Atlases to Reduce UI Draw Calls; Configuring Font Rendering Quality; Using AutoMerged Wind Bending Effects; Adding Detail Bending Effects; Adding Grass Manually; Adding Vegetation; Create virtual reality projects in Lumberyard.

## Placing UI Canvases in the 3D World

### Placing UI Canvases in the 3D World

Rather than confining a UI canvas to screen space, you can attach it straight onto an object out in the 3D world. The trick is to render the canvas into a texture and then apply that texture through a material on a 3D mesh.

Any material on any kind of entity will happily display a texture that a UI canvas renders. That said, when players need to click or otherwise interact with the canvas out in the world, a component entity is mandatory.

For a working demonstration of a canvas attached to a 3D object, load the **UiIn3DWorld** level that ships with the Samples Project.

Run through every step below when the canvas has to be interactive. When interaction isn't needed, stop after step 5.

**To place a UI canvas on an object in the 3D world**

1. [Create your UI canvas file](ui-editor-creating-canvases.md). Within the [canvas properties](ui-editor-canvas-properties.md), tick **Render to texture** and type a name into the **Render target** text box. The name is yours to choose, though convention prefixes it with `$` so it stands apart from other texture assets.

1. Within the level, build a [component entity](creating-entity.md).

1. Using the **Entity Inspector**, [add to this component entity](creating-adding-components.md) a **UI Canvas Asset Ref**, which names the canvas and can optionally auto-load it when the level loads.

1. Over in the [**Material Editor**](mat-surface-types.md), make a material that draws on the render target texture your canvas produces. Beneath **Texture Maps**, set the texture file name for **Diffuse**.

1. Attach a [Mesh](component-static-mesh.md) component to the component entity and pick the mesh asset you want your canvas mapped onto. Point the **Material override property** at the material you just made.

1. Attach both a **[Mesh Collider]** and a **Static Physics** component. This entity needs physics because a ray cast maps a mouse or touch input onto the corresponding spot on the UI canvas in the world.

1. Attach a **UI Canvas on Mesh** component. Fill in a canvas name under the **Render target override** property when you want several instances of the canvas loaded on different meshes showing distinct states; otherwise leave it empty.

## Using Texture Atlases to Reduce UI Draw Calls

### Using Texture Atlases to Reduce UI Draw Calls

A single draw call from the UI shader can merge as many as 16 textures. Once you go past that ceiling, texture atlases let you bring the draw-call count back down.

Choosing which textures belong in an atlas breaks into two parts:

1. Identify the canvases whose draw calls texture atlases could trim.

1. Decide which textures go into which atlases.

The Lumberyard Editor console is where you collect the data behind those decisions.

**To determine the textures to add to a texture atlas**

1. Within the Lumberyard Editor console, set the `ui_DisplayDrawCallData` console variable to **1** so draw call information appears for every loaded canvas, as shown below.

```
   ui_DisplayDrawCallData 1
   ```

1. Look at the final **XTex** column in the draw call information. The **XTex** column counts the draw calls that occur once the shader's 16-texture ceiling is hit. A texture atlas brings that count down.

1. Within the Lumberyard Editor console, run the `ui_ReportDrawCalls` console command, which writes a draw-call report for every active canvas to a text file.

1. Open the `lumberyard_version\dev\Cache\your_project_name\pc\user\log\LyShine\drawcallreport.txt` log file.

1. At the bottom of the report, read these two sections to work out which textures to atlas.

```
   --------------------------------------------------------------------------------------------
   Textures used on multiple canvases that are causing extra draw calls
   --------------------------------------------------------------------------------------------
   ```

```
   --------------------------------------------------------------------------------------------
   Per canvas report of textures used on only that canvas that are causing extra draw calls
   --------------------------------------------------------------------------------------------
   ```

1. As you decide which textures to atlas, weigh these points:
   + An atlas only cuts draw calls when its textures appear on screen together. So, to reduce draw calls, group textures that share screen time into the same atlas.

For instance, say you have texture sets A and B. Set A's textures appear in one screen state and set B's in another. Here, put set A into one atlas and set B into a separate one.
   + An atlas defaults to a maximum size of `4096x4096`.

Since that caps how many textures fit in one atlas, it's good practice to have the UI load several separate atlases.

For more on the `ui_DisplayDrawCallData` and `ui_ReportDrawCalls` commands, see [Debugging UI Canvases](ui-editor-debugging-ui-canvases.md).

## Configuring Font Rendering Quality

### Configuring Font Rendering Quality

Lumberyard's built-in UI system, `LyShine`, draws text from font textures. On-screen text quality depends on the font texture's size, how many character slots it holds, and how large the text itself renders on screen.

Follow this section's procedures to set font size and texture for quality text rendering.

### Font Texture Width and Height Attributes

Fonts are described in XML through `*.font` files. A `.font` file's XML sets various parameters—among them where the source TTF/OTF asset lives and key properties governing how the font renders. The `Engine/Fonts/default-ui.font` file that ships with the Lumberyard project contains the following.

```
<fontshader>
    <font path="Vera.ttf" w="512" h="256"/>
    <effect name="default">
        <pass>
        </pass>
    </effect>
    <effect name="drop_shadow">
        <pass>
        </pass>
        <pass>
            <color r="0" g="0" b="0" a="1"/>
            <pos x="1" y="1"/>
        </pass>
    </effect>
</fontshader>
```

This line governs the font texture resolution.

```
<font path="Vera.ttf" w="512" h="256"/>
```

Here the font texture resolves at 512x256. That resolution, together with the character-slot count, is a key factor in font rendering quality.

### Character Slots

In Lumberyard, a font texture is split logically into equal-sized slots, each giving every character (glyph) the same amount of room. With no extra configuration, the default is 128 unique characters (16 rows * 8 columns).

When you support a language rich in unique characters—Chinese, Japanese, or Korean, say—the default 128 slots may fall short and need more configuration. Otherwise, 128 is likely plenty for most languages. The notes on character slots below go deeper into Lumberyard's font rendering pipeline.

As a string renders, its count of *unique* characters differs from its total character count (its length). The number of slots in a font texture only caps how many unique characters can render in one frame.

For instance, here's a font definition giving a font texture `1 (1x1)` texture slot.

```
<font path="Vera.ttf" w="512" h="512" widthslots="1" heightslots="1"/>
```

The defaults for `widthslots` and `heightslots` are *16* and *8*. As the example shows, though, you can configure the slot count (here `1`). This font can draw one unique character to the screen any number of times, like this string.

AAAA

`AAAA` has 1 unique character and a length of 4. This texture configuration can draw that character without limit (a string of any length) so long as the string holds only that single character. This font can't draw the next string, though.

AABB

With just a single slot available, the texture has no room to hold both the upper-case 'A' glyph and the upper-case 'B' glyph and draw them in one frame. Rendering that string means raising the slot count via the `widthslots` and `heightslots` parameters.

Here's another example.

```
<font path="NotoSansSC-Regular.otf" w="4096" h="4096" widthslots="128" heightslots="128"/>
```

Here the texture is `4096x4096` with `128x128` (16,384) character slots total. Divide the texture size (4096x4096) by the slot count (128x128) and each character gets a 32x32 pixel space. This setup renders over 16,000 unique characters at 32-pixel size in one frame.

### Font Size

Because a font texture forms a logical grid, a simple calculation gives each character its real estate:
+ Font texture width / `widthslots` = slot width
+ Font texture height / `heightslots` = slot height

Here `widthslots` is the count of slots across the texture's width (x-axis) and `heightslots` is the count across its height (y-axis).

In the `default-ui.font` example from the prior section, the texture was 512x256. Taking the character slots at their defaults (16x8):
+ 512 / 16 = 32 (slot width)
+ 256 / 8 = 32 (slot height)

So a 512x256 font texture renders pixel-perfect characters at 32x32 pixels.

Grasping these calculations helps you settle on the right font texture size for your game UI.

**To determine the right font texture size for your game UI**

1. [Create the font `.font` file](ui-fonts-adding-fonts.md#create-font-xml-file) for the font you'll use.

1. Begin with an arbitrary font texture size, such as the 512x256 from the earlier example.

1. Use the **UI Editor** to mock up a canvas whose elements carry text components using your `.font` file.

1. In the **UI Editor**'s **Properties** pane, under **Text** and then **Font Size**, try out font sizes until you land on the one that suits your case.

1. Once you've settled on the font size, apply the formula below to work out the font texture width and height:
   + Texture width = Font size * `widthslots`
   + Texture height = Font size * `heightslots`
**Note**
The default for `widthslots` and `heightslots` is *16* and *8*, giving 128 total slots. When you need to render more than 128 unique characters per frame—for example with Chinese, Japanese, or Korean—raise these values to match.

1. Edit your `.font` to use the texture size you calculated.

**Note**

Font texture sizes need not be a power of 2 (128, 256, 512, 1024, 2048, and so on). The width does have to be a multiple of `widthslots` (default 16), and the height a multiple of `heightslots` (default 8).
You can keep several `.font` files pointing at the same TTF/OTF file yet carrying different font texture sizes.
For instance, some caption text might only ever appear small, while other screens—a menu, perhaps—want the same look and feel from the same font but larger, and so need a higher-resolution texture. Separate `.font` files for each case, each with texture settings tuned for ideal quality, get you there.

## Using AutoMerged Wind Bending Effects

### Using AutoMerged Wind Bending Effects

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Wind motion on automerged vegetation is physically accurate, driven by a mix of wind environment properties and assorted vegetation properties. Grass is the recommended use case for it.

By merging multiple meshes across several sectors that share the same material and texture, automerged vegetation lowers draw-call counts while still letting you scatter grass patches of any quantity or size across the terrain. Single grass-blade objects can be painted on the terrain as well as on brushes at independent heights, and they get fused into larger chunks on the fly.

Switching AutoMerged on causes touch bending, vertex colors, and detail bending settings to be disregarded entirely, leaving the AutoMerged parameters as the sole driver of vegetation movement. For more information, see [Adding Touch (Collision) Bending Effects](vegetation-bending-touch-intro.md) and [Adding Detail Bending Effects](vegetation-bending-detail-intro.md).

**To enable AutoMerged vegetation and set parameters**

1. On the **Terrain** tab of the **Rollup Bar**, click **Vegetation**, **Add Vegetation Object**.

1. Open the **Objects** tree and pick the grass object you intend to change.

1. Tick the **AutoMerged** check box, then tune the following parameter values:
   + **Stiffness** – Sets how stiff the vegetation is
   + **Damping** – Sets the level of damping applied to the bending motion
   + **AirResistance**–- Sets a degree of bending comparable to the **Bending** parameter described in [Setting the Detail Bending Parameter](vegetation-bending-detail-intro.md#vegetation-bending-detail-params).

Acting together, the four AutoMerged parameters govern how much and what kind of bending the vegetation object shows as it responds to wind and breezes. For more information, see, [Adding Global Wind](weather-wind-global.md).

## Adding Detail Bending Effects

### Adding Detail Bending Effects

The procedural sway of larger foliage stirred by wind or comparable forces is what detail bending describes. You drive that motion through vertex colors painted in your DCC tool.

For detail bending to work cleanly, keep the polygon spread on your foliage geometry even and well tessellated; otherwise visual artifacts can show up.

**Contents**
+ [Defining Vegetation Vertex Colors with a DCC Tool](#vegetation-bending-detail-vertex-colors)
+ [Setting the Detail Bending Parameter](#vegetation-bending-detail-params)

### Defining Vegetation Vertex Colors with a DCC Tool

Detail bending on vegetation objects is specified through vertex colors. All three RGB channels are used by Lumberyard to steer how the geometry moves. Edit and inspect each channel on its own inside your DCC tool.

As you paint the vertices, lead off with the blue channel to rough in the vegetation object's overall motion. Then move to the red channel with vertex color mode set to additive, working at a low opacity so the effect builds up gradually. Finish with the green channel, again with vertex color mode set to additive and a low opacity so the effect accumulates slowly.

****

| Color | RGB Values | Bending Influence |
| --- | --- | --- |
| Red | 255/0/0 | Irregular bending at the outsides – movement of smaller shapes. Random sinusoidal noise with a high frequency. The red channel works only if the surface normals of the vegetation face horizontally. If the leaf is flat and all normals face up, the red channel has no effect. |
| Green | 0/255/0 | Delays the start of the movement – used to create variations.Random sinusoidal noise with a high frequency.Values less than 0, 255, 0 delay the start of the sinusoidal noise. |
| Blue | 0/0/255 | Bends the leaves up and down – movement of the big shapes. Random sinusoidal noise with a low frequency. Values less than `0`, `0`, `255` introduce a greater amount of the noise. Only the blue channel can stop all movement. You can use the blue channel for the unmoving parts of vegetation, such as the base of a blade of grass or where a leaf attaches to its stem. Also use the blue channel on tree trunks so that they sway in the wind. |

With every channel painted, export your asset as an `.fbx` file. The outcome may resemble what follows.

**Example**

![[Example of painted channels final image.]]

### Setting the Detail Bending Parameter

After the vertex colors are defined, the **Bending** parameter for detail bending still has to be set. That value drives the procedural bending applied to vegetation and runs from `0` to `100`, where `0` produces no bending and `100` gives the strongest effect under environmental wind.

For more information, see, [Adding Global Wind](weather-wind-global.md).

**To set the vegetation detail bending parameter**

1. From Lumberyard Editor, choose **Tools**, **Terrain Tool** and then choose **Vegetation**.

1. Within the **Vegetation** section, click the first icon ![[Image NOT FOUND]] to add a vegetation object.

1. From the dialog box, pick your vegetation object and click **OK**.

1. Inside the **Vegetation** section, choose the asset you want to change, then set its **Bending** parameter anywhere from `0.0` to `100`.
![[Example of a tree object with detail bending parameter set.]]

1. With your vegetation object selected, click **Paint Objects**, then click in the viewport to drop the vegetation object.

1. To change the vegetation material, right-click the asset in the **Vegetation** section and choose **Go To Object Material**.

Doing so launches the **Material Editor**, where the material and its [Vegetation Shader](shader-ref-vegetation.md) can be edited.

1. In the **Material Editor**, pick the material assigned to the asset whose vertex colors you painted in your DCC.

Beneath **Shader Generation Params**, turn on the following options:
   + **Detail bending**
   + **Leaves** or **Grass**, depending on your use

Checking these options causes several fresh **Shader Params** to show up.

1. Tune the following parameters to reach the look you're after.
   + **Bending branch amplitude** – Drives the amplitude of the blue-painted vertices.
   + **Bending edges amplitude** – Drives the amplitude of the red-painted vertices.
   + **Detail bending frequency** – Drives how frequently the detail bending occurs.

The example below relies on the `am_aspen_01_group.cfg` file from Starter Game.
**Example**
[[See the AWS documentation website for more details]]
**Example**

## Adding Grass Manually

### Adding Grass Manually

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Painting grass into your terrain is fast, but going the manual route conserves memory while giving you finer control and a more believable effect.

**To manually add grass**

1. From Lumberyard Editor, click **Tools**, **Material Editor**.

1. Open the tree on the left and choose a fitting asset.

1. Beneath **Material Settings**, pick the **Vegetation** shader.

1. Beneath **Shader Generation Params**, pick **Grass**.

1. Tweak the remaining settings and parameter values until you get the look you want.

1. Click **Assign Object to Item**, then close Material Editor.

1. Depending on your terrain, you may need to tick the **AlignToTerrain** check box on the **Terrain** tab of the **Rollup Bar**.

1. Click to drop grass into your level, repeating as often as needed.

**Note**
Newly added or moved grass can occasionally jump around. That happens when you drop vegetation somewhere too crowded to hold it; the vegetation then snaps back to its previous spot and shows a red outline. From there you can reposition it elsewhere or remove it.

## Adding Vegetation

### Adding Vegetation

Realistic trees, bushes, grasses, and other plant life can all be added to your Lumberyard terrain.

**Topics**
+ [Vegetation Best Practices](#vegetation-best-practices)
+ [Vegetation Recommendations](#vegetation-best-recommendations)
+ [Vegetation Texture Mapping](terrain-vegetation-trees.md)
+ [Adding Trees and Bushes](vegetation-trees.md)
+ [Adding Grass](vegetation-grass-intro.md)
+ [Adding Vegetation Bending Effects](vegetation-bending-intro.md)
+ [Vegetation Parameters](vegetation-params-ref.md)
+ [Vegetation Debugging](vegetation-debugging.md)
+ [Using SpeedTree 8 for Lumberyard](vegetation-speedtree-lumberyard-intro.md)

### Vegetation Best Practices

As you add vegetation to your terrain level, bear in mind the following best practices, recommendations, and guidelines.
+ Place vegetation by hand to get the tightest control and the best results.
+ Place grass manually to conserve memory.
+ Hold the polygon count on grass blades down as low as you can.
+ Stay within an 8-meter diameter for grass patches; that size strikes a balance between performance and coverage.
+ Specular and opacity texture maps aren't needed on grasses and small plants. For more information, see [Working with Textures](mat-texture-intro.md).
+ Author the **Opacity** texture at a far lower resolution than the rest of the maps.
+ For realistic results, set a **Glossiness** value of 8 or higher.
+ Apply wind bending to grass using the automerged method.
+ Cap touch bending at 72 bones per tree.

### Vegetation Recommendations

When you build vegetation in your DCC tool, the following settings are recommended.

****

| Vegetation | Polygon Range | Texture Size | Proxies | Material IDs |
| --- | --- | --- | --- | --- |
| Grass | 0-300 | 512x512 | Bending | Grass, grass proxy |
| Bushes | 300-600 | 1024x1024 | Bending, collision | Leaf, leaf proxy |
| Small Trees | 600-1000 | (2) 1024x1024 | Bending, collision ** | Trunk, leaf, leaf proxy |
| Large Trees |  | (2) 1024x1024 | Bending, collision *** | Trunk, leaf, leaf proxy, trunk proxy |

** Smaller breakable tree trunks are physicalized.

*** Larger non-breakable tree trunks are not physicalized.

## Create virtual reality projects in Lumberyard

### Create virtual reality projects in Lumberyard

Lumberyard's [virtual reality](ly-glos-chap.md#virtual_reality) system brings the OculusRift and HTC Vive head-mounted displays (HMD) onto PC gaming systems. Before you put on either head-mounted display, read the manufacturer's safety guide:
+ [Oculus Rift Health and Safety Warning]
+ [HTC Vive Safety and Regulatory Guide]

Turn on Lumberyard's virtual reality support by adding the right [Virtual Reality Gem(s)](virtual-reality-configuring.md) in the Project Configurator and then [building your project](game-build-intro.md). Enabling the right Virtual Reality Gem(s) makes your project able to work with the supported virtual reality device(s) once some extra configuration is done.

Use [console variables (CVARs)](virtual-reality-cvars.md) to switch on and adjust configurable parts of the virtual reality system, including resolution and performance specs.

Gameplay scripting for the HMD device can be done through Script Canvas.

For information on Lua scripting functions for VR, see [VR Lua Functions](lua-scripting-ref-vr.md).

**Topics**
+ [Configuring your Project for Virtual Reality](virtual-reality-configuring.md)
+ [Configuring Required Console Variables](virtual-reality-cvars.md)
+ [Using the InstantVR Slice](virtual-reality-instant-vr.md)
+ [Previewing your Virtual Reality Project](virtual-reality-preview.md)
+ [Debugging your Virtual Reality Project](virtual-reality-debug.md)
+ [Using EBus Request Bus Interface for Virtual Reality](virtual-reality-ebus.md)
+ [VR Lua Functions](lua-scripting-ref-vr.md)
