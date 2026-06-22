# Physically Based Shaders Pbs Gem, Primitive Assets Gem, Packaging Your Assets, White Box Gem ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Physically Based Shaders \(PBS\) Gem; Primitive Assets Gem; Packaging Your Assets; White Box Gem; Get Input Color; Get Input Number; Get Input String; Get Input Vector2; Get Input Vector3; Get Input Vector4; Temporal Antialiasing and Supersampling.

## Physically Based Shaders \(PBS\) Gem

### Physically Based Shaders (PBS) Gem

What the Physically Based Shader (PBS) Reference Gem amounts to is a tidy set of 32 sample materials ready to drop onto a **[Mesh](component-static-mesh.md#component-static-mesh-properties)** component. Built on the [Illum Shader](shader-ref-illum.md), they span a broad spread of surface types — from matte through shiny, metallic, and reflective. For more information about rendering physically based materials, see [Shader Rendering System](mat-shaders-intro.md).

New projects switch the PBS Reference Gem on by default, as does the default **Samples Project**. Previewing, editing, and applying a material to a mesh all happen in the **Material Editor**.

The walkthrough below sketches a very basic flow for putting a PBS Reference Gem material on an object. It assumes your project is **Samples Project**, Lumberyard's default.

**To apply materials contained in PBS Reference Gem**

1. Open a level in Lumberyard.

1. [Create a new entity](creating-entity.md).

1. [Add](component-working-adding.md) a [Mesh](component-static-mesh.md#component-static-mesh-properties) component to your entity.

1. Over in the [**Entity Inspector**](component-entity-inspector.md), find the **Mesh** component and, by the **Mesh Asset** property, choose '**…**' to point at an asset.

When the **Pick Static Mesh** dialog opens, navigate to `\SamplesProject\Objects\Primitives`, choose any of the `.cgf` files there, and choose **OK**.
![[The file cylinder_001.cgf is selected in the Pick Static Mesh dialog]]

Whatever object you chose shows up in your **Viewport**.
![[The cylinder appears in the Viewport]]

1. Check that your object is still selected.

Bring up the Material Editor by pressing **M** or by going to **Tools**, **Material Editor**.

1. In the navigation pane of the **Material Editor**, navigate to `\Gems\PBSreferenceMaterials\Assets\materials\pbs_reference`.

Choose one of the `.mtl` files shown.
![[The file car_paint.mtl is selected in the Material Editor]]

1. On the **Material Editor**'s toolbar, choose the **Assign Item to Selected Object** icon.
![[Click the Assign Item to Selected Objects icon in the toolbar]]

Move or close the **Material Editor** so your **Viewport** is in view.

The material you assigned now sits on your object.
![[The assigned material is applied to the cylinder in the Viewport]]

## Primitive Assets Gem

### Primitive Assets Gem

What the Primitive Assets Gem supplies are unit-size (1x1x1) primitive objects, physics-enabled and wearing a gray checkerboard texture. That texture is RGB middle gray (127,127,127) and sRGB middle gray (187,187,187), and diffuse, normal, and specular maps ship with it. Each primitive model comes with import settings, a material, and a slice; every slice holds the object mesh together with the right **Shape** and **Rigid Body Physics** components. Use them to drop cube, sphere, and cylinder objects into a level and move them around, set up a placeholder, or kick the tires on Lumberyard Editor features.

The primitive objects' asset files live in the `\lumberyard_version\dev\Gems\PrimitiveAssets\Assets` directory.

There are two ways to bring the primitive objects into a game project:
+ Spin up a fresh project from the **Default** template in the Project Configurator. Projects made from that template get the Primitive Assets Gem turned on automatically.
+ Switch the Primitive Assets Gem on for a project you already have, in the Project Configurator.

For more information, see [Creating a Game Project in Lumberyard](configurator-projects.md#creating-a-game-project).

![[Image NOT FOUND]]

## Packaging Your Assets

### Packaging Your Assets

Your assets have to sit inside your Lumberyard game project's root directory before they can go into a new gem, because that's how the Lumberyard Asset Pipeline imports them and turns them into assets the engine can use. Having moved and imported them, test the assets in Lumberyard to confirm they still behave as expected. Only then do you relocate the verified assets into the gem directory structure that was set up when you created the gem.

**Tip**
A namespace-style workflow or acronyms when naming the asset directories inside gems is recommended, since it heads off clashes with assets that share a name.
For instance, slipping an extra directory in between `Assets` and `Textures` keeps your textures from colliding with another gem's identically named ones. The layout might end up like this:
`lumberyard_version\dev\Gems\gem_name\Assets\example_name\Textures\CommonTextureName.tif`

**To package your assets**

1. Set up your asset directory.

1. Make a directory directly under your game project's root. The **Samples Project**, for example, has its game project root at `\dev\SamplesProject`.

1. Drop your assets into that new directory, together with any related files and subfolders holding files the assets depend on, such as textures. Preserve the original folder structure inside the asset directory so relative paths in your assets don't break.

1. If you'd like, add extra subdirectories for organization. Just fix up any file references the reshuffle might break.

1. Bring the assets into Lumberyard by launching it. The Asset Processor spots the new assets on its own and imports them.

1. Verify and test the assets.

1. In Lumberyard, open a level and locate your asset directory in the **Asset Browser**. Should the **Asset Browser** be closed, click **Tools**, **Asset Browser** to open it.

1. Drag the assets into the level and confirm they look and behave correctly. Make any needed fixes, such as assigning textures or swapping materials.

1. Save whatever changes you made to the assets, then close Lumberyard.

1. Move the contents of the asset root directory you set up in Step 1 — including the metadata files the Asset Processor generated — into the new gem's `Assets` directory, found at `\dev\Gems\gem_name\Assets`.
**Note**
The Gem's `Assets` directory maps to the root of your project folder. For example, if your asset is in `\dev\project_name\my_asset\`, then it maps to the gem at `\dev\Gems\my_gem\Assets\my_asset\`.

## White Box Gem

### White Box Gem

****

| --- |
| This feature is an [experimental] release and is subject to change. |

The White Box Gem delivers two tools as components — the **White Box** component and the **White Box Collision** component. Reach for the **White Box** component to rough out proxy geometry for your entities quickly, and pair the **White Box Collision** component with it to give those entities a collision surface for PhysX simulations.

### What is white boxing?

*White boxing* names a fast, iterative design process. Using simple modeling tools, you create proxy geometry that pins down the shape and dimensions of 3D objects and environments. The geometry this produces sits at a very low polygon count yet captures the size and shape of the eventual assets reasonably well. White box entities carry a basic material — and, where needed, simple collision and physics materials. Once made, these process entities can pass to artists who refine them into polished production entities.

Within Lumberyard you build entities with the White Box component, using its editing tools to sketch 3D assets fast as the building blocks of a level. Since white box meshes are made in Lumberyard Editor through the component entity system, those entities can also pick up functionality from other components, scripts among them. A quick build-and-test loop lets you arrive at refined, working entities before you commit to production-ready art. The white box geometry and entities that result then act as templates for the production assets. The whole approach is fast, deeply iterative, and easy on the budget.

### Enable the White Box Gem

For the **White Box** and **White Box Collision** components to be available in Lumberyard, build and configure your project with the White Box Gem turned on.

**To enable the White Box Gem**

1. Use Project Configurator to add the **White Box Gem** to your project.
**Note**
The White Box Gem has no dependencies. That said, if you plan to use the **White Box Collision** component, enable the PhysX Gem as well.

1. Configure your project. Use the following command.

```
   lmbr_waf configure
   ```

1. Build your project. Use the following command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
   ```

For more on Gems, see the [Gems documentation](gems-system-gems.md).

### White Box component information

For details on the **White Box** component, see [White Box component](component-white-box.md).

For details on the **White Box Collision** component, see [White Box Collider component](component-white-box-collider.md).

## Get Input Color

### Get Input Color

Hands back an input parameter's value as a color. Every channel, the alpha included, is treated as floating point. Reach for this node when the substance data type is `Float4`.

**Note**
This node accepts every substance data type — `Float1` through `Float4` and `Integer1` through `Integer4`. When the input parameter carries fewer dimensions, though, the missing ones come back set to `0`.
No range conversion happens here. If, say, an `Integer4` substance data type holds (`255`, `0`, `0`, `255`), it returns as (`255.0`, `0.0`, `0.0`, `255.0`) — beyond the usual `0.0`-to-`1.0` span of a color value.

**Contents**
+ [Inputs](#get-input-color-node-input)
+ [Outputs](#get-input-color-node-output)

![[GetInputColor gets the color value for a procedural material's parameter.]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to query. |
| Input Name | String | The name of the input parameter to return. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Color | Color | The value of the specified input parameter.  Returns (`0.0`, `0.0`, `0.0`, `0.0`) if the value can't be found. |

## Get Input Number

### Get Input Number

Hands back an input parameter's value as a number. Reach for this node when the substance data type is `Float1` or `Integer1`.

**Note**
This node accepts every substance data type — `Float1` through `Float4` and `Integer1` through `Integer4`. Where the dimensions don't line up, however, the input parameter's surplus dimensions are dropped.

**Contents**
+ [Inputs](#get-input-number-node-input)
+ [Outputs](#get-input-number-node-output)

![[GetInputNumber gets the numeric value for a procedural material's parameter.]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to query. |
| Input Name | String | The name of the input parameter to return. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Number | Number | The value of the specified input parameter.  Returns `0` if the value can't be found. |

## Get Input String

### Get Input String

Hands back an input parameter's value either as a string or as an image.

When the input parameter is a `string` type, the node hands back the text value; when it's an `image` type, the node hands back the path name of the image file.

**Contents**
+ [Inputs](#get-input-string-node-input)
+ [Outputs](#get-input-string-node-output)

![[GetInputString gets the string value for a procedural material's parameter.]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to query. |
| Input Name | String | The name of the input parameter to return. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| String | String | The value of the specified input parameter. |

## Get Input Vector2

### Get Input Vector2

Hands back an input parameter's value as a Vector2. Reach for this node when the substance data type is `Float2` or `Integer2`.

**Note**
This node accepts every substance data type — `Float1` through `Float4` and `Integer1` through `Integer4`. Should the input parameter carry fewer dimensions, the missing ones come back set to `0`; should it carry more, the extras are dropped.

**Contents**
+ [Inputs](#get-input-vector2-node-input)
+ [Outputs](#get-input-vector2-node-output)

![[GetInputVector2 gets the Vector2 value for a procedural material's parameter.]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to query. |
| Input Name | String | The name of the input parameter to return. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Vector2 | Vector2 | The value of the specified input parameter.  Returns `0` if the value can't be found. |

## Get Input Vector3

### Get Input Vector3

Hands back an input parameter's value as a Vector3. Reach for this node when the substance data type is `Float3` or `Integer3`.

**Note**
This node accepts every substance data type — `Float1` through `Float4` and `Integer1` through `Integer4`. Should the input parameter carry fewer dimensions, the missing ones come back set to `0`; should it carry more, the extras are dropped.

**Contents**
+ [Inputs](#get-input-vector3-node-input)
+ [Outputs](#get-input-vector3-node-output)

![[GetInputVector3 gets the Vector3 value for a procedural material's parameter.]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to query. |
| Input Name | String | The name of the input parameter to return. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Vector3 | Vector3 | The value of the specified input parameter.  Returns `0` if the value can't be found. |

## Get Input Vector4

### Get Input Vector4

Hands back an input parameter's value packaged as a Vector4. Pair this node with the `Float4` and `Integer4` substance data types.

**Note**
Every substance data type works here too — `Float1` through `Float4` and `Integer1` through `Integer4`. When the input parameter carries fewer dimensions than requested, the remaining dimensions come back set to `0`.

**Contents**
+ [Inputs](#get-input-vector4-node-input)
+ [Outputs](#get-input-vector4-node-output)

![GetInputVector4 gets the Vector4 value for a procedural material's parameter.]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to query. |
| Input Name | String | The name of the input parameter to return. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Vector4 | Vector4 | The value of the specified input parameter. Returns `0` if the value can't be found. |

## Temporal Antialiasing and Supersampling

### Temporal Antialiasing and Supersampling

Supersampling is an antialiasing technique aimed at smoothing the jagged, stair-stepped edges (aliasing) that show up in images. It samples a higher-resolution rendering to work out each pixel's average color before shrinking that back down to the target size. Those averaged values ease the transitions along a color edge, which softens the jaggedness.

Supersampling eats memory, so Lumberyard leans on temporal antialiasing (TAA) as an approximation of it. Where supersampling looks at pixels across space, TAA looks at frames across time — even when the camera holds still. Each new frame is projected onto the one before it and the samples are mixed into an accumulation buffer. The approach cuts down ghosting during motion and gives you a dial for how much antialiasing your graphics need. You can aim for crisp images or for softer, blurrier ones, and you can still fall back on supersampling when you want extremely high quality.

TAA helps tame aliasing coming from:
+ Specular highlights and bright pixels — the effect is most pronounced once you stack convolution filters like **Depth of Field** or **Bloom** on top.
+ Geometric and alpha-tested edges.

You set up TAA through the `r_AntialiasingMode` console variable, by editing the platform configuration file, or by writing a level configuration file that carries this setting.

### Controlling Antialiasing

These are the antialiasing modes Lumberyard offers through the `r_AntialiasingMode` console variable.

****

| Mode | Console Variable Value | Description |
| --- | --- | --- |
| No antialiasing | 0 | Turns off postprocessing-based antialiasing. Handy for debugging, or whenever the technique adds nothing. You might instead bump the resolution if you'd rather not spend system resources on antialiasing. |
| FXAA | 1 | Switches on fast approximate antialiasing (FXAA), which smooths edges with a postprocessing edge-detection pass. |
| SMAA (1TX) | 2 | Switches on subpixel morphological antialiasing (SMAA), an advanced postprocessing approach that detects edges so it can filter them. It folds in a basic temporal antialiasing component but leaves subpixel jitter unhandled. |
| TAA | 3 | Switches on temporal antialiasing (TAA). This is the default mode. |

The next table covers the extra console variables you can tune for temporal antialiasing.

****

| Console Variable | Description |
| --- | --- |
| r_AntialiasingModeEditor | Sets whether subpixel jitter is applied in the editor. Doing so can remove jittering artifacts on helper objects, at the cost of giving up antialiasing on static scenes.Valid values: 0 = disables this mode 1 = enables this mode |
| r_AntialiasingTAAClampingFactor | Sets the clamping factor, measured in standard deviations — the threshold that caps the TAA response. Raising it yields a steadier scene with less flicker but more ghosting; lowering it trims ghosting while letting through more aliasing and flicker.Valid values: 0.75 – 2.0 |
| r_AntialiasingTAAJitterPattern | Chooses the sampling pattern used for temporal antialiasing.Valid values: 0 = no subsamples 1 = 2x 2 = 3x 3 = 4x 4 = 8x 5 = sparse grid, 8x8 6 = random 7 = Halton 8x (default) 8 = Halton random |
| r_AntialiasingTAALuminanceMax | Caps incoming luminance ahead of temporal filtering to keep the image stable, since overly bright pixels tend to ghost and trigger bloom artifacts.Default value: 100.0 |
| r_AntialiasingTAAMotionDifferenceMax | Sets how far a pixel's speed may diverge from its history counterpart before that pixel is treated as fully disoccluded. Lower settings reduce ghosting but bring more aliasing on disoccluded pixels. |
| r_AntialiasingTAAMotionDifferenceMaxWeight | Sets the blend weight given to the current frame at the maximum speed difference (the value from the r_AntialiasingTAAMotionDifferenceMax console variable).Valid values: 0 = 100% of the history pixel 1 = 100% of the current pixelDefault value: 0.5 |
| r_AntialiasingTAANewFrameFalloff | Holds the time, in seconds, the history signal takes to reach 63% of the source signal. Smaller values converge faster, which can cut ghosting while admitting some aliasing; larger values converge more slowly. Since larger values may do little for stability, tune the color clamping factor before touching this one.Default value: 0.15 |
| r_AntialiasingTAASharpening | Drives the sharpening filter that helps preserve sharpness — useful when temporal antialiasing blurs a scene that's in motion.Default value: 0.2 |
| r_AntialiasingTAAUseAntiFlickerFilter | Cuts jitter-driven flickering in certain situations.Valid values: 0 = disables this mode 1 = enables this mode |
| r_AntialiasingTAAUseJitterMipBias | Applies mipmap biasing to textures while jitter is on, producing a scene with less blur but more flicker.Valid values: 0 = disables this mode 1 = enables this modeDefault value: 1 |
| r_AntialiasingTAAUseVarianceClamping | Turns on variance color clamping to help curb ghosting, though it may add flicker to the scene. Only this mode is affected by the r_AntialiasingTAAClampingFactor console variable.Valid values: 0 = disables this mode 1 = enables this modeDefault value: 0 |

The images below show the spread of graphics quality you can reach depending on the antialiasing setting in play.

![Image NOT FOUND]

### Temporal Antialiasing Limitations

Temporal antialiasing (TAA) is a cheap option that knocks down aliasing from every source and handles most content well. Because it draws on screen-space data from earlier frames, TAA runs into trouble in these situations:
+ Moving objects occlude others. Here the newly revealed regions in the current frame have no history value to blend against, which can surface as ghosting.
+ Moving objects lack motion vectors, which can leave faint smearing. No motion vectors get generated for merged vegetation, for particles that aren't CGF-based, or for transparent materials. With certain high-frequency signals, the most visible artifact is flickering from subpixel jitter that swings between bright and dark pixels.
+ The content packs many subpixel triangles and normals. In that case the subpixel detail can flicker under temporal subpixel jitter. As a bright edge ringed by dark pixels shrinks, the neighborhood clamping heuristic makes the pixels flip between light and dark.
+ Transparency doesn't write depth. Here some transparent content can show faint smearing artifacts.

In those situations, you may be better served by subpixel morphological antialiasing (SMAA) or fast approximate antialiasing (FXAA).

### Temporal Antialiasing Best Practices

Keep these recommendations in mind whenever you work with temporal antialiasing (TAA).
+ Author content so that it aliases as little as you can manage.
+ Apply level of detail (LOD) to strip subpixel detail from distant objects.
+ Lean on the anti-flicker filter to ease flickering. The `r_AntialiasingTAAUseAntiFlickerFilter` console variable is on by default.

### Controlling Supersampling

Beyond antialiasing, Lumberyard also offers supersampling for top-tier rendering quality. It renders the scene at a raised resolution and then downscales the result to land on smooth, steady edges. That elevated internal resolution makes supersampling costly to run, so it fits only games meant for high-end machines.
