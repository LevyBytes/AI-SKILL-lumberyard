# Material Settings, 3Dsmax Fur Previsualization, Maya Fur Previsualization, Glass Shader ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Material Settings; 3DSMax – Fur Previsualization; Maya – Fur Previsualization; Glass Shader; HumanSkin Shader; Illum Shader.

## Material Settings

### Material Settings

Fur material parameters let you dial in exactly how the fur looks.

These textures are supported for fur rendering:

****

| Parameter Name | Description |
| --- | --- |
| Diffuse | The texture used for the mesh. |
| Normal Map | Adjustments for per-vertex normals. Note that a busy normal map may reduce the appearance of anisotropic specular highlights, as the normals do not align across the mesh as well. |
| Specular | Specularity of the mesh. |
| Fur Heightmap | A grayscale texture that specifies how fur fades out at different frequencies over the mesh. Without this texture, fur appears blurry and without definition to strands. |

![[Example shader parameters for fur rendering.]]

The default fur **Shader Params** are these:

****

| Parameter Name | Value Range | Description |
| --- | --- | --- |
| Fur Fins Alpha Test | [0.0, 1.0] | Alpha test value used for fin and shadow passes, if enabled. |
| Fur Length (cm) | [0.0, 100.0] | Maximum length of fur, in centimeters. |
| Fur Maximum Gravity | [0.0, 5.0] | Maximum amount of gravity to apply to fur. |
| Fur Stiffness | [0.0, 1.0] | Rigidity of the fur. Higher values cause less bending to occur. |
| Indirect bounce color | Color | Tint for bounce light from global illumination. |
| SSS Falloff | [0.0, 5.0] | Falloff speed for subsurface scattering influence. |
| SSS Strength | [0.0, 5.0] | Initial strength of subsurface scattering influence. |
| Threshold for writing depth | [0.0, 1.0] | For alpha blended fur, the alpha threshold for writing depth. Using this, alpha blended fur works well with post effects such as depth of field. |

Turning on **Fur Color Data** under **Shader Generation Params** brings up these extra parameters:

****

| Parameter Name | Value Range | Description |
| --- | --- | --- |
| Fur Base Intrusion | [0.0, 1.0] | Percentage of scaled fur length per vertex to move the base mesh in the negative normal direction. With this parameter, a mesh can provide a similar silhouette with or without fur. |
| Fur Combing Bias | [0.0, 5.0] | Defines how quickly fur combs from the normal direction to the per-vertex combing direction. |
| Wind Scale | [0.0, 1.0] | Scale of local wind speed to apply to the fur. |

Turning on **Wind bending** under **Shader Generation Param** brings up these extra parameters in **Shader Params**:

****

| Parameter Name | Value Range | Description |
| --- | --- | --- |
| Wind Frequency | [0.0, 10.0] | Speed at which the wind moves through a set pattern of amplitudes. |
| Wind Phase | [0.0, 10.0] | Phase offset for wind applied to this material. |
| Wind Scale | [0.0, 1.0] | Scale of local wind speed to apply to the fur. |

Turning on **Fur Blendlayer** or **Fur Blend color** under **Shader Generation Params** brings up these extra parameters in **Shader Params**:

**Note**
With both **Fur Blendlayer** and **Fur Blend color** enabled, Lumberyard applies only **Fur Blendlayer**.

****

| Parameter Name | Value Range | Description |
| --- | --- | --- |
| Fur Self Shadowing Bias | [0.0, 5.0] | Defines how quickly the blendlayer or blend color fades to the primary diffuse texture color. |
| Fur Self Shadowing Color | Color | With Fur Blend color, the color to apply at the base of the fur. |
| Fur Self Shadowing Map | Texture | With Fur Blendlayer, the texture to apply at the base of the fur. Uses the same UV set as the diffuse texture. |

Turning on **Scale fur length** under **Shader Generation Params** folds the entity's scale into the fur length the mesh uses.

Turning on **Model Space Z Up** under **Shader Generation Params** makes fur combing compute as Z-up rather than Y-up.

**Note**
On materials that use the **Fur** shader, Lumberyard disregards the **Opacity** setting (under **Opacity Settings**) and the **Emissive Intensity (kcd/m2)** setting (under **Lighting Settings**).

## 3DSMax – Fur Previsualization

### 3DSMax – Fur Previsualization

![[Example of using 3DSMax fur previsualization.]]

**To visualize fur on a mesh**

1. Make sure your renderer is set to **Legacy Direct3D**:

1. Bring up the **Preference Settings** dialog by going to **Customize**, **Preferences**.

1. Pick the **Viewports** tab. The driver in use shows under **Display Drivers**.
![[Example selecting the driver to visualize fur for a mesh.]]

1. Should it not read **Direct3D 9.0**, click **Choose Driver**, pick **Legacy Direct3D** from the drop-down menu, and click **OK**.
![[Example for displaying driver selection.]]

1. Bring up the **Material Editor** by going to **Rendering**, **Material Editor**, **Compact Material Editor**.

1. Pick a material you'd like to set up for fur, then click the button just right of the submaterial drop-down menu (it may read "Standard").

Pick **DirectX Shader** and opt to discard the old material.
![[Example of selecting a material to set for the fur.]]

1. Click in the filename box. Browse to your Lumberyard install folder and pick `dev\Tools\maxscript\fx\Fur.fx`.
![[Example of selecting the fur file name.]]

1. Within the **Fur.cgfx Parameters** section, set at least the following:
   + **Enable Fur Combing** (disabled/unselected if you haven't prepared your mesh with vertex colors for fur combing)
   + **Use Base Fur Diffuse Map** (unselected/disabled)
   + **Color Texture**
   + **Fur Heightmap**

1. In the viewport, pick your mesh or sub-mesh. Over in the **Material Editor**, click **Assign Material to Selection**.
![[Select the mesh or sub-mesh material picker.]]

**To apply vertex colors on a mesh**

1. With your object selected, open the **Modify** panel. From the **Modifier List** drop-down menu, pick **VertexPaint**.
![[Example apply vertex colors for a mesh.]]

1. For fur combing, set the **Channel** to **Vertex Color**.

For fur length scaling, set the **Channel** to **Vertex Alpha**.

1. For fur combing:

1. Click the color swatch under the eraser button and pick the direction you want.

1. Press the **Paint** or **Paint All** button to lay the combing direction onto the mesh.
**Note**
Since meshes default to a white vertex color, it helps to start by **Painting All** with RGB(128, 128, 128). That gives you a default "no combing" baseline to work from.

1. For fur length scaling:

1. Click the color swatch under the eraser button and set the length scale you want in the red channel.

1. Press the **Paint** or **Paint All** button to lay the length scaling onto the mesh.

## Maya – Fur Previsualization

### Maya – Fur Previsualization

![[Example Maya fur visualization.]]

**To visualize fur on a mesh**

1. Confirm that the **Cgfx Shader** is turned on.

Within Maya, go to **Windows**, **Settings/Preferences**, **Plug-in Manager**.

Locate `cgfxShader.mll` in the list and confirm that both **Loaded** and **Auto load** are checked.

Restart Maya if you changed anything.
![[Example for setting the cgfxShader parameter.]]

1. Bring up the **Hypershade** editor by going to **Rendering Editors**, **Hypershade**.
![[Example Hypershade editor.]]

1. Make a new material: within the **Hypershade** window, go to **Create**, **Materials**, **Cgfx Shader**.
![[Example of creating a new material in the Hypershade editor.]]

1. Over in the **Property Editor**, click the folder icon beside the **CgFX File** text box.
**Note**
Should the **Property Editor** not be showing, go to **Windows**, **Property Editor**.
![[Example of navigating to the .cgfx file.]]

1. Browse to your Lumberyard install folder and pick `dev\Tools\Maya\fx\Fur.cgfx`.

1. Within the **Fur.cgfx Parameters** section, set at least the following:
   + **Enable Fur Combing** (disabled/unselected if you haven't prepared your mesh with vertex colors for fur combing)
   + **Use Base Fur Diffuse Map** (selected/enabled)
   + **ColorSampler**
   + **FurHeightmapSampler**
![[Example fur height map sampler parameters.]]

1. Pick the mesh or sub-mesh you want to visualize fur on, then right-click-hold on the CgFX shader material in **Hypershade**. Pick **Assign Material to Selection**.

1. In the main viewport, hit 6 so that **Shaded Display (with texture maps)** is turned on.

1. Tune fur settings on the material however you like.

**To apply vertex colors on a mesh**

1. Turn on fur combing for the material: on the **Fur.cgfx Parameters**, pick **Enable Fur Combing**.
![[Example of enabling fur combing.]]

1. Bring up the **Paint Vertex Color Tool** by clicking the square box next to **Color**, **Paint Vertex Color Tool**.

1. Because Maya won't let you paint alpha on its own across an RGBA color set, start by painting RGBA to set fur length scaling:

1. Over in the tool's **Color** section, choose **RGBA** for the **Channels**.

1. Click the color swatch beside **Color value**. Enter `0.5`, `0.5`, `0.5` as the color using the **RGB, 0.0 to 1.0** mode.

1. Put the alpha value at whatever fur scaling you want.

1. Adjust any other tool settings you need, then apply fur scaling to your mesh.

1. Next, paint RGB on its own to set combing:

1. Over in the tool's **Color** section, choose **RGB** for the **Channels**.

1. Click the color swatch beside **Color value**. Pick the direction you want.

1. Adjust any other tool settings you need, then apply fur scaling to your mesh.

## Glass Shader

### Glass Shader

For windows and other glass objects, the Glass shader handles refractive, tint, fog, and cracking effects on both breakable and non-breakable glass. If non-refractive effects on non-breakable glass are all you need, reach for the [Illum Shader](shader-ref-illum.md) instead.

A few points worth remembering with the Glass shader:
+ Ambient diffuse lighting from cube maps is ignored.
+ For all ambient lighting, the shader relies solely on the sky color.
+ Aside from the sun, deferred lights have no effect on transparent glass objects.
+ Sun shadows can't be received by the shader.

### Shader Parameters

**Back light scale**
Governs how much light makes it through the glass.
Default value: 0.5

**Blur Amount**
Governs how much blur is applied.
For this parameter to apply, the **Blur refraction – PC Only** shader generation parameter must be enabled.
Default value: 0.5

**Bump Map Tiling**
Tiles the bump map on its own, apart from diffuse.
Default value: 1

**Bump Scale**
Sets the bump scale for reflection and refraction.
Default value: 0.005

**Cloudiness Masks Blur**
Restricts blur to the cloudy areas only.
For this parameter to apply, the **Tint map – Tint/Gloss/Spec** shader generation parameter must be enabled.
Default value: 0

**Cloudiness Masks Gloss**
Reduces the gloss in cloudy areas.
For this parameter to apply, the **Tint map – Tint/Gloss/Spec** shader generation parameter must be enabled.
Default value: 0.5

**Fog color**
Sets the fog color.
For this parameter to apply, the **Depth Fog** shader generation parameter must be enabled.
Default value: 255,255,255

**Fog cutoff end depth**
Sets the distance, in meters, beyond which the fog stops getting any denser.
For this parameter to apply, the **Depth Fog** shader generation parameter must be enabled.
Default value: 20

**Fog density**
Sets the fog density.
For this parameter to apply, the **Depth Fog** shader generation parameter must be enabled.
Default value: 1

**Indirect bounce color**
Sets how much color bounces in indirectly.
Has no effect when the **Depth Fog** shader generation parameter is enabled.
Default value: 136,136,136

**Tint Cloudiness**
Tunes how cloudy the tinted areas look.
Default value: 0

**Tint Color**
Lays a tint color over the glass.
Default value: 255,255,255

### Shader Generation Parameters

**Use Diffuse map**
Turns on the diffuse map for dirt and the like. An alpha channel is required.

**Environment map**
Turns on the environment map as its own separate texture.

**Tint map – Tint/Gloss/Spec**
Turns on the RGB spec map, with the red channel driving tint, the green channel cloudiness, and the blue channel specular.

**Use Tint Color Map**
Turns on the Tint Color map. Used for multicolored glass, which goes into the custom Tint Color map slot.

**Blur refraction – PC Only**
Turns on blurring of whatever objects show through the glass.

**Depth Fog**
Turns on depth fog behind the glass surface.

**Disable Lights**
Turns off the reflection of lights.

## HumanSkin Shader

### HumanSkin Shader

For drawing skin and its various physical traits — color, oiliness, pores, stubble, and wrinkles — turn to the HumanSkin shader.

### Shader Parameters

**Detail bump scale**
Governs how strong the detail normal map is.
For this parameter to apply, the **Detail normal map** shader generation parameter must be enabled.
Default value: 0

**Displacement bias**
For details, see Tessellation and Displacement.
For this parameter to apply, the **Displacement mapping** shader generation parameter must be enabled.
Default value: 0.5

**Displacement height scale**
For details, see Tessellation and Displacement.
For this parameter to apply, the **Displacement mapping** shader generation parameter must be enabled.
Default value: 1

**Indirect bounce color**
Sets how much color bounces in indirectly.
Default value: 136,136,136

**Melanin**
Governs how much pigment is in the skin.
Default value: 0

**SSS Index**
Alters the subsurface scattering (SSS) index.
Default value: 1.2

**Tessellation face cull**
For this parameter to apply, the **Displacement mapping** shader generation parameter must be enabled.
Default value: 0.75

**Tessellation factor**
For this parameter to apply, the **Displacement mapping** shader generation parameter must be enabled.
Default value: 1

**Tessellation factor max**
For this parameter to apply, the **Displacement mapping** shader generation parameter must be enabled.
Default value: 32

**Tessellation factor min**
For this parameter to apply, the **Displacement mapping** shader generation parameter must be enabled.
Default value: 1

**Translucency Multiplier**
Governs how strong the SSS feature is.
Default value: 0

**Wrinkles blend**
Governs how strong the wrinkle map is.
For this parameter to apply, the **Wrinkle blending** shader generation parameter must be enabled.
Default value: 1.0

### Shader Generation Parameters

**Decal map**
Turns on a decal map, which gets blended over the diffuse map.

**Detail normal map**
Turns on a tiled detail map for pores and fine details (_ddn).

**Displacement mapping**
Turns on displacement mapping, which calls for a height map (_displ).

**Phong tessellation**
Turns on a rough approximation of smooth surface subdivision.

**PN triangles tessellation**
Turns on a rough approximation of smooth surface subdivision.

**Subsurface Scattering Mask**
Turns on use of the diffuse map alpha as an SSS amount multiplier.

**Wrinkle blending**
Turns on use of the subsurface map alpha for wrinkle blending.

## Illum Shader

### Illum Shader

Of all the shaders, Illum sees the most use. With it you can build a wide range of effects.

### Shader Parameters

**Blend Factor**
Governs how visible the blended layer is.
Using this parameter calls for the **Blendlayer** shader generation parameter to be enabled.
Default value: 8

**Blend Falloff**
Governs the blending falloff.
Using this parameter calls for the **Blendlayer** shader generation parameter to be enabled.
Default value: 32

**Blend Layer 2 Tiling**
Governs how the second blend layer tiles.
Using this parameter calls for the **Blendlayer** shader generation parameter to be enabled.
Default value: 1

**Blend Layer 2-Diffuse(Tint)**
Governs the diffuse (tint) of the second blend layer.
Using this parameter calls for the **Blendlayer** shader generation parameter to be enabled.

**Blend Layer 2-Smoothness**
Governs the smoothness of the second blend layer.
Using this parameter calls for the **Blendlayer** shader generation parameter to be enabled.
Default value: 10

**Blend Layer 2-Specular**
Governs the specular intensity of the second blend layer.
Using this parameter calls for the **Blendlayer** shader generation parameter to be enabled.
Default value: 132, 132, 132

**Blend Mask Tiling**
Governs how the blend mask tiles.
Using this parameter calls for the **Blendlayer** shader generation parameter to be enabled.
Default value: 1

**Detail bump scale**
Sets the detail bump scale.
Using this parameter calls for the **Detail mapping** shader generation parameter to be enabled.
Default value: 0.5

**Detail diffuse scale**
Sets the diffuse detail blend scale.
Using this parameter calls for the **Detail mapping** shader generation parameter to be enabled.
Default value: 0.5

**Detail gloss scale**
Sets the gloss detail blend scale.
Using this parameter calls for the **Detail mapping** shader generation parameter to be enabled.
Default value: 0.5

**Dissolve Color**
Sets the edge's color whenever edge thickness exceeds 0
Using this parameter calls for the **Dissolve FX** shader generation parameter to be enabled.
Default value: 255,255,255

**Dissolve Edge Thickness**
Sets how thick the **Dissolve Color** border runs around the edge of the effect.
Using this parameter calls for the **Dissolve FX** shader generation parameter to be enabled.
Default value: 0
Valid values: 0.000 to 1

**Dissolve Noise Map**
A grayscale map laying out the dissolve pattern. The black areas go first, the white areas last.
Shows up under **Texture Maps** once you enable the **Dissolve FX** shader generation parameter.

**Dissolve Percentage**
Governs how much of the texture dissolves.
Using this parameter calls for the **Dissolve FX** shader generation parameter to be enabled.
Default value: 0
Valid values: 0.000 to 1

**Height bias**
Governs the height bias.
Using this parameter calls for the **Parallax occlusion mapping** shader generation parameter to be enabled.
Default value: 0.5

**Indirect bounce color**
Lays an extra color tint over the reflection.
Default value: 136,136,136

**OBM Displacement**
Governs how much displacement offset bump mapping (OBM) applies.
Using this parameter calls for the **Offset bump mapping** shader generation parameter to be enabled.
Default value: 0.01

**POM Displacement**
Governs how much displacement parallax occlusion mapping (POM) applies.
Using this parameter calls for the **Parallax occlusion mapping** shader generation parameter to be enabled.
Default value: 0.01

**Self shadow strength**
Lets movable objects — interactive objects or game characters, say — cast shadows on themselves and one another. Without self-shadowing, if a character lays their right arm over the left, the right arm casts no shadow onto the left arm.
Using this parameter calls for the **Parallax occlusion mapping** shader generation parameter to be enabled.
Default value: 3

**Roughness maximum footprint**
Sets the largest projected pixel footprint area allowed at any point in the scene.
Using this parameter calls for the **Specular Antialiasing** shader generation parameter to be enabled.
Valid value ranges: 0–10

**SAA Roughness Boost**
Sets how strongly the effect gets applied.
Using this parameter calls for the **Specular Antialiasing** shader generation parameter to be enabled.
Valid value ranges: 0–10

**SSS Index**
Governs the subsurface scattering profile (SSS) and its amount.
Valid value ranges: 0.01–0.99 for marble; 1.00–1.99 for skin.
Default value: 1.2

### Shader Generation Parameters

**Detail mapping**
Turns on detail mapping. This option needs a **Detail** map, selectable under the **Texture Maps** heading.

**Use UV set 2 for detail map**
Turns on a second UV channel, where one exists, for the detail map.

**Offset bump mapping**
Turns on offset bump mapping. This option needs a heightmap, selectable for the **Normal Map** option under the **Texture Maps** heading.

**Dissolve FX**
Turns on the dissolve effect. Picking this parameter enables the **Dissolve Noise Map** under **Texture Maps** plus three **Shader Parameters**: **Dissolve Color**, **Dissolve Edge Thickness**, and **Dissolve Percentage**.
Together, these three parameters shape the dissolve effect.
Suppose, for instance, that your **Dissolve Color** is *white*, **Dissolve Edge Thickness** is *0.1*, and **Dissolve Percentage** is *0.5*. Then anywhere on the **Dissolve Noise Map** surface below *0.5* (the **Dissolve Percentage** value) is fully transparent. The band from *0.5* to *0.6* — a span of *0.1* (the **Dissolve Edge Thickness** value) — renders white (the **Dissolve Color** value). From *0.6* to *1.0*, things stay untouched and show the original material.

**Vertex Colors**
Permits fake ambient occlusion. It also lends the model added depth and contrast.
You have to add vertex colors to the geometry in the DCC tool.

**Decal**
Gives a material a decal look once enabled. Decal planes usually sit right up against other geometry.
Use this parameter to head off flickering and [z-fighting](ly-glos-chap.md#z_fighting) where faces sit close together.

**[Parallax occlusion mapping](mat-maps-parallax-blending.md)**
Turns on parallax occlusion mapping. This option needs a heightmap, selectable for the **Normal Map** option under the **Texture Maps** heading.

**Displacement mapping**
Turns on displacement mapping. This option needs a heightmap, selectable for the **Normal Map** option under the **Texture Maps** heading.

**Phong tessellation**
Turns on the rough approximation of smooth surface subdivision.

**PN triangles tessellation**
Turns on the rough approximation of smooth surface subdivision.

**Blendlayer**
Turns on blending of the normal-mapped diffuse layer over the base material.

**Use UV set 2 for [blendlayer](mat-maps-blend.md) maps**
Turns on a second UV channel, where one exists, for blend layer texture maps and the blend mask.

**Use UV set 2 for emittance map**
Turns on a second UV channel, where one exists, for the emittance map.

**DetailMap mask in Diffuse alpha**
Turns on the diffuse map alpha for masking detail maps. This option lets you mask the decal using the alpha channel in the RGBA texture map.

**[Silhouette POM](mat-maps-parallax-spom.md)**
Turns on parallax occlusion mapping with silhouettes. This option needs a heightmap, selectable for the **Normal Map** option under the **Texture Maps** heading.

**Depth Fixup**
Turns on writing depth for depth of field and postprocessing.

**Specular Antialiasing**
Turns on specular antialiasing. Switch this on for highly glossy highlights on curved surfaces, which are hard to render without specular shimmering and crawling. The feature estimates the subpixel region of the scene across which the specular normal distribution function ought to be filtered, basing that region on each pixel's projected size. The normal distribution function (NDF) within the specular bidirectional reflection distribution function (BRDF) is then filtered over that region, cutting down shimmering, crawling, and other specular aliasing artifacts. The method barely touches GPU performance, holds up temporally, and is compatible with the deferred shading system in Lumberyard. The feature also works alongside normal maps as well as normal-map filtering techniques.

**Occlusion Map**
Turns on support for a single-channel occlusion map. Where one is supplied, indirect light's sway over a surface gets reduced. As each pixel's occlusion is worked out, the map's value takes over whenever it occludes more than the occlusion figured dynamically; failing that, the map goes unused.

**Dynamic Lighting for Transparency**
Transparent materials (those with an alpha under `100`) using this option render through a full lighting pass. That lighting pass draws the object with a forward pass, forcing it to be fully lit under any kind of light. The parameter yields a better visual result while also asking more of the GPU.
