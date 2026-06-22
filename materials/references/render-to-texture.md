# Render To Texture, Road

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Render to Texture; Road.

## Render to Texture

### Render to Texture

****

| --- |
| This is a [preview] feature whose behavior may still change. |

The **Render to Texture** component captures a scene from a chosen camera and writes the result into a texture. Typical uses include rear-view mirrors, security-camera displays, and showing 3D models directly in the viewport.

Before this component will work, the [Render to Texture](gems-system-render-to-texture.md) gem has to be turned on. The steps for turning gems on are covered in [Enabling Gems](gems-system-using-project-configurator.md).

![[Render to Texture gem in the Project Configurator.]]

**Topics**
+ [Adding the Render to Texture Component in a Scene](#adding-render-to-texture-to-scene)
+ [Adding a Render Target to a UI Element](#adding-render-target-to-UI-element)
+ [Render to Texture Properties](#component-render-to-texture-properties)
+ [EBus Request Bus Interface](#component-render-to-texture-ebus)
+ [EBus Notification Bus Interface](#component-render-to-texture-notification-ebus)
+ [Known Limitations](#component-render-to-texture-limitations)

### Adding the Render to Texture Component in a Scene

**Example**
In this setup, entity (**1**) carries both a **[Camera](component-camera.md)** component and a **Render to Texture** component and is pointed at a game object, entity (**2**). On entity (**1**), a render target is named through the **Render to Texture** component. That render target is then referenced as the diffuse texture inside a material file, and applying that material to entity (**3**) makes the render target show up in the viewport.

![[Render to Texture component in the viewport.]]

**To use the Render to Texture component**

1. Within Lumberyard Editor, add an entity to the viewport. Details are in [Creating an Entity](creating-entity.md).

1. From the **Entity Inspector**, click **Add Component**.

1. Pick the **Camera** component, choose **Be this camera**, and then aim the camera entity at an object in your level by driving it with the viewport camera controls.

1. Back in the **Entity Inspector**, click **Add Component**.

1. Choose the **Render to Texture** component.

1. Under **Texture name**, type a name whose first character is `$`, for instance `$rendertarget`.
**Note**
That leading `$` signals to Lumberyard that the texture is not read from disk. Omit it and Lumberyard attempts to find the texture file on disk, which can hurt performance.

1. Bring up the **Material Editor** by choosing **Tools**, **Material Editor**, or by pressing **M**.

1. Use the **Add New Item** icon to make a material, give it a name such as `RenderToTexture`, and then click **Save**.

1. Within the **Texture Maps** section, set **Diffuse** to the **Texture name** you chose earlier, such as `$rendertarget`.

1. From the **Asset Browser**, find `primitive_plane.cgf`, then select it and drag the file into the viewport.

1. Apply the material to the primitive plane entity. Under the **Mesh** component, set the **Material override** property to the material file you built, such as `RenderToTexture.mtl`.

The primitive plane entity now displays the texture coming from the **Render to Texture** component.

### Adding a Render Target to a UI Element

The render target can also be assigned to an **Image** component on a UI element. As an example, you might make the render target show inside a button or other selectable object within a UI menu.

For more information, see [Visual Components](ui-editor-components-visual.md).

**Example**
A camera entity (**1**) is aimed at the **Render to Texture** entity (**2**), which carries a **Render to Texture** component. Here the **Texture name** is `$rendertarget`.

![[Add the render target for the UI Editor.]]

**To add a render target to a UI Image component**

1. Work through steps 1 through 6 of the earlier procedure. See [Adding the Render to Texture Component in a Scene](#adding-render-to-texture-to-scene).

1. Within Lumberyard Editor, choose **Tools**, **UI Editor**.

1. In the **UI Editor**, make a new UI canvas or open an existing one.

1. Right-click the canvas and choose **New**, **Element from Slice Library**, **Image**.

1. On the **Image** component, open the **SpriteType** drop-down menu and pick **Render target**.

1. For **Render target name**, supply the same texture name used in the **Render to Texture** component, such as `$rendertarget`.

The UI **Image** component then shows the render target inside the **UI Editor**.
![[Add the render target to the Render target name in an Image component.]]

### Render to Texture Properties

![[Render to Texture component properties.]]

These are the properties exposed by the **Render to Texture** component.

****

| Name | Description |
| --- | --- |
| **Camera** | The entity holding a **Camera** component that supplies the view. Reference an entity that lacks a **Camera** component and only its position and orientation are taken from it.  Leave this empty and the property falls back to the entity that the **Render To Texture** component is attached to. |
| **Texture name** | The name of the texture being rendered into. Stick to the Lumberyard convention and begin the texture name with `$`. That is the marker Lumberyard uses for render targets. |
| **Max FPS** | The ceiling, in frames per second, on how often this view refreshes. |
| **Width** | The render texture's width, measured in pixels. |
| **Height** | The render texture's height, measured in pixels. |
| **Apply Gamma** | Turns on gamma correction for the texture. When the texture feeds a material shown in the main view, keep this off, since gamma already gets applied to the whole scene in post-processing.   As a best practice, when render targets are used in the UI, clear **Apply Gamma** and avoid selecting **Render Target sRGB** on the UI **[Image](ui-editor-components-image.md)** component. Should the texture look too dark, though, either property can be set. |
| **Alpha Mode** | The following values are available: [[See the AWS documentation website for more details]] [[See the AWS documentation website for more details]] |
| **Enable Ocean** | Turns on rendering of the ocean within the render target. |
| **Enable Terrain** | Turns on rendering of terrain within the render target. |
| **Enable Vegetation** | Turns on rendering of vegetation within the render target. |
| **Enable Shadows** | Turns on rendering of shadows within the render target. |
| **GSM LODs** | How many global shadow map levels of detail ([LOD]) are applied to the render to texture scene. Set this to `-1` to fall back on whatever the `e_GsmLodsNum` console variable is currently set to. |
| **GSM range** | The global shadow map range applied to the render to texture scene.  Set this to `-1` to fall back on the current `e_GsmRange` console variable value. |
| **GSM range step** | The global shadow map range step applied to the render to texture scene.  Set this to `-1` to fall back on the current `e_GsmRangeStep` console variable value. |
| **Antialiasing Mode** | The following values are available: [[See the AWS documentation website for more details]] |
| **Display Debug Image** | Shows debug overlay images, but only inside Lumberyard Editor. |
| **Update in editor** | Lets the render target keep updating outside of game mode while you work in Lumberyard Editor. |

### EBus Request Bus Interface

The event bus (EBus) interface lets this component talk to other components across your game.

For more information, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| `GetTextureResourceId` | Retrieves the render target's resource ID.  A returned `-1` means the render target is not valid. | None | integer | Yes |
| `SetAlphaMode` | Assigns the render target's alpha mode. | `0` = Disabled `1` = Opaque `2` = Depth based | None | Yes |
| `SetCamera` | Chooses the entity carrying a **Camera** component to render from. | `EntityID` | None | Yes |
| `SetEnabled` | Switches rendering to the texture on or off. | `0` = Disable `1` = Enable | None | Yes |
| `SetMaxFPS` | Assigns the top refresh rate for this render target, expressed in frames per second. | `FPS` | None | Yes |
| `SetWriteGamma` | Switches gamma correction on or off. | `0` = Disable `1`= Enable | None | Yes |

### EBus Notification Bus Interface

The event bus (EBus) interface lets this component talk to other components across your game.

For more information, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| `OnPreRenderToTexture` | Fires just before texture rendering starts for each **Render to Texture** component. | None | None | Yes |
| `OnPostRenderToTexture` | Fires once texture rendering completes for each **Render to Texture** component. | None | None | Yes |

### Known Limitations

On Windows, the **Render to Texture** component runs on DirectX 11.

### Prevent Graphical Artifacts When Render to Texture is Active with the Following CVARs

Pushes the object LOD update to the start of the frame rather than letting it happen at the tail of the prior frame. Skip setting this console variable and LOD flickering can show up.

For more information about setting console variables, see [Using the Console Window](console-intro.md).

```
e_LodForceUpdate=1
```

Switches off streaming-system precaching, which helps because the camera tends to jump a long way while render to texture is running.

```
e_AutoPrecacheCameraJumpDist=0
```

Switches on subpixel morphological antialiasing (SMAA) in place of temporal antialiasing (TAA).

```
r_AntialiasingMode=2
```

Switches off volumetric fog.

```
e_volumetricFog=0
```

Switches off multi-GPU mode.

```
r_MultiGPU=0
```

Switches off sparse voxel octree global illumination (the SVOGI gem).

```
e_GI=0
```

While the **Render to Texture** component is active, flickering or black or blurry textures can appear if the streaming system starts thrashing. Scenes that consume a lot of texture memory are especially prone to this.

The remedy is to raise `r_TexturesStreamPoolSize`, or to set **Max FPS** to `0` so the component refreshes every frame. Either change can give the streaming system room to prioritize textures.

**Tip**
To check whether streaming thrash is behind the artifacts, set `r_TexturesStreamingDebug` to `2`. That console variable lists the textures being streamed in along with their memory consumption.

### Unsupported Features in the Render Target

Because they don't function with more than one camera, the **Render to Texture** component does not support the features below.
+ TAA and SMAA
+ Lens flares
+ Sun shafts
+ Volumetric fog
+ CBuffer (constant buffer) occlusion (vis areas are supported)
+ Motion blur
+ Merged mesh vegetation
+ Shadows cache

## Road

### Road

****

| --- |
| This is a [preview] feature whose behavior may still change. |

Use the **Road** component to lay down paths inside Lumberyard Editor. By draping a texture over the existing terrain texture, you can build roads that hug the terrain's contours. The **Align heightmap** feature pairs with the **Road** component to reshape terrain to match the height and curve of a road you've placed.

The **Road** component is only available once you enable the **Roads and Rivers** gem. For more information, see [Add modular features and assets with Gems](gems-system-gems.md).

To define its course along the X, Y, and Z axes, the **Road** relies on the **[Spline](component-spline.md)** component. Once a road is placed, its spline points stay editable.

**Note**
A road can be regenerated at runtime by editing its spline, but the operation is slow. Continuously editing the spline at runtime is not recommended.

**Topics**
+ [Road Properties](#road-properties)
+ [Creating a Road](#creating-a-road)
+ [Modifying Road Width](#modifying-road-width)
+ [Setting Road Material Properties](#setting-road-materials)
+ [Using Roads to Modify Terrain](#using-roads-to-modify-terrain)
+ [Erasing Vegetation](#erasing-road-vegetation)
+ [RoadRequestBus Interface](#component-road-ebus-request)
+ [RoadsAndRiversGeometryRequestsBus Interface](#component-roadsandriversgeometryrequestsbus-ebus)

### Road Properties

![[Road component properties.]]

Here are the **Road** properties:

****

| Name | Description |
| --- | --- |
| Global width | How wide the road is. |
| Per-Vertex Width Modifiers | A width at one vertex that gets added to or subtracted from the global width. For more information, see [Modifying Road Width](#modifying-road-width). |
| Elements | The road's points, or vertices. Each vertex takes either a positive or a negative number. |
| Segment length | The length of an individual segment. Shorter segments raise the polycount that forms the road surface. Use smaller segment lengths for a road with smooth corners. |
| Tile length | The length of the road's texture. Tune Tile length together with Segment length so textures don't stretch. |
| Sort priority | A priority you can apply for cases where one road is drawn above or below another. |
| View distance multiplier | How far away the road stays visible. Raising the number extends the visibility range.  It defaults to `1`. |
| Minimum spec | The lowest system configuration level at which the effect shows. Configurations below the chosen value cause the road to disappear. Pick from Low, Medium, High, VeryHigh, and Never.Default value: **Low** |
| Road material | Assigns the road's material. For more information, see [Setting Road Material Properties](#setting-road-materials). |
| Ignore terrain holes | When on, the road texture draws over terrain holes. |
| Border width | The width of the border that extends out from each side of the road. Use it together with the [**Align heightmap**](#using-roads-to-modify-terrain) feature. |
| Erase width | How far back from the road's edges vegetation gets cleared. A value of `0` clears only the vegetation sitting on the road. Positive values widen the cleared band beyond the road's edge, while negative values leave some vegetation inside the road's borders.  For more information, see [Erasing Vegetation](#erasing-road-vegetation). |
| Erase variance | Adds randomness to vegetation removal so the road edges read more naturally. |

### Creating a Road

**To create a road**

1. [Create an entity.](creating-entity.md)

1. [Add](component-working-adding.md) the **Road** component.

1. Add the **[Spline](component-spline.md)** component.

The road's path and shape come from the **Spline** component. To learn how to add, remove, and edit individual points, see [Spline](component-spline.md).

A new road comes with the default material **defaultRoad**. By default the **Spline** component uses the **Linear** **Spline Type** and holds four vertices (0, 1, 2, 3). For a road that curves smoothly, switch to the [**Bezier**](component-spline.md#spline-type-bezier) **Spline Type**.

![[Basic road with default road material and four vertices placed with Linear Spline Type.]]

### Modifying Road Width

To change the road's width, adjust its **Global width** property. Changing that property affects every point on the road at once.

When you need finer control, tune individual points through the **Per-Vertex Width Modifiers** property.

![[Per-Vertex Width Modifications with four Elements]]

**To adjust the width of individual points**
+ Within the **Road** component properties, type a positive or negative number into the property you want to change.

A negative number is subtracted from the **Global width** property, while a positive one is added to it. Setting `0` keeps that point at the global width.
**Example**

This road has a global width of `2`, and the chosen point's width is set to `5`, giving the point a total width of `7`.
![[Road with one vertex widened]]

### Setting Road Material Properties

Because roads are [Decals](component-decal.md) laid along a spline, setting up a road material works much like setting up a decal material.

A road material has to use the [Illum Shader](shader-ref-illum.md), and it should also switch on the **Decal** and **Vertex Colors** parameters under **Shader Generation Params**.

**To open the **Material Editor****

1. Within Lumberyard Editor, choose **Tools**, **Material Editor**, or press **M**.

1. Pick the road material, expand **Shader Generation Params**, and select the parameters below:
****Vertex Colors****
Turns on a blend fadeout at each end of the road. The fadeout runs from 100% to 0% across the length of the final step, and neither the textures nor the alpha channel affect it.
****Decal****
Turns on alpha blending along the road's sides, drawn from the diffuse texture's alpha channel.

![[Road with one vertex widened.]]

**Example**
**Vertex Colors** is on in the left image and off in the right image.

![[Road with Vertex Color enabled and disabled.]]

### Using Roads to Modify Terrain

Roads can also be used to reshape the terrain.

**To modify the terrain with roads**

1. [Create a road.](#creating-a-road)

1. Shape the road by moving its individual vertices. For more information, see [Spline](component-spline.md).

1. Within the **Road** component's properties, under **Terrain Editing**, set the **Border width**. That parameter controls how wide the slope at the road's edges is.

1. Click **Align heightmap**.

**Example**
This image shows a road that has been built and shaped but not yet aligned.

![[Road not yet aligned with terrain.]]

**Example**
This image shows the road and terrain once aligned with a **Border width** of `5`.

![[Road aligned with terrain with Border width of 5.]]

**Example**
This image shows the road and terrain once aligned with a **Border width** of `20`.

![[Road aligned with terrain with Border width of 5.]]

### Erasing Vegetation

Vegetation around the borders of a road can be cleared away.

**To erase vegetation**

1. Within the **Road** component's properties, under **Vegetation Editing**, set the **Erase width**. That parameter controls how much vegetation gets cleared at the road's edges.

1. Set the **Erase variance**. That parameter randomizes vegetation removal so the edge reads more naturally.

**Example**
This image shows the road with no vegetation cleared.

![[Road with no vegetation erased.]]

**Example**
This image shows the road with **Erase width** at `0`.

![[Road with Erase width set to 0.]]

**Example**
This image shows the road with **Erase width** at `1` and **Erase variance** at `5`.

![[Road with Erase width set to 1 and Erase variance set to 5.]]

### RoadRequestBus Interface

Through the `RoadRequestBus` EBus interface, the request functions below let you communicate with the other components in your game.

For more information about using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| Rebuild | Kicks off a complete rebuild of the road object, covering both geometry and render node generation. | None | None | Yes |
| SetIgnoreTerrainHoles | Chooses whether the road texture is permitted to draw over terrain holes. | Boolean | None | Yes |

### RoadsAndRiversGeometryRequestsBus Interface

Through the `RoadsAndRiversGeometryRequestsBus` EBus interface, the request functions below let you communicate with the other components in your game.

For more information about using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| `SetVariableWidth` | Assigns the variable width along the river by spline index. | AZ::u32, float | None | Yes |
| SetGlobalWidth | Assigns one uniform global width across the road or river. This value is added on top of the variable width that the spline width attribute supplies. With no width attribute set, the spline geometry keeps a uniform width equal to this value. | float | None | Yes |
| SetTileLength | Assigns the tile length, the texture mapping scale running along the geometry spline. | float | None | Yes |
| SetDesiredGranularity | Assigns the desired granularity, the polygon size along the road or river. Smaller numbers produce more polygons. | float | None | Yes |
