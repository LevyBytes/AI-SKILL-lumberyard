# Material Variables, Set Input Color, Set Input Number, Set Input String ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Material Variables; Set Input Color; Set Input Number; Set Input String; Set Input Vector2; Set Input Vector3; Set Input Vector4; Set Skybox Material; Common\.Cloud Shader; DistanceClouds Shader; Fur Shader; Fur Combing; Fur Console Variables; Fur Features; Bending; Motion Bending; Wind Bending; Level of Detail.

## Material Variables

### Material Variables

Nodes such as **Find by Name**, **Load by Name**, or **Clone** hand your script a material that stays valid for only a single frame; once that frame ends, the reference goes stale. To hold onto a material across frames so the rest of your script can keep using it, stash it inside a **Variable Material** node. This is also the node to reach for whenever you want to locate or load a material a single time as the game begins.

For details on building variable nodes, see Managing Script Canvas Variables.

**Note**
Before a material variable node does anything useful, you have to point its variable at a real material using a node like **Find by Name**, **Load by Name**, or **Clone**.

**Contents**
+ Get Material Variable Node
  + Inputs
  + Outputs
+ Set Material Variable Node
  + Inputs
  + Outputs
+ Material Variable Node Example

### Get Material Variable Node

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Material | Material | Sends the variable's current material. |

### Set Material Variable Node

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material | Material | Sets the variable's current material. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

### Material Variable Node Example

In the walkthrough below, a material variable node drives a material that pulses red.

1. Inside the **Variable Manager**, a variable material node called *MyMaterial* is declared.

1. A **Load by Name** node points at the `materials/gettingstartedmaterials/grid` material file, and a **Set MyMaterial** node captures that node's output into the variable.

1. At half-second intervals, the **Get MyMaterial** node feeds the variable into a **Set Param Color** node, cycling the material's **diffuse** parameter between red and white.

**Example**
Picture two entities: one carries the `primitive_cylinder.cfg` mesh and the other the `primitive_sphere.cfg` mesh, yet both reference the same `grid.mtl` material file. Running the Script Canvas graph recolors every entity that has that material assigned to it.

## Set Input Color

### Set Input Color

Assigns a color to an input parameter's value. Every color channel, alpha included, is treated as floating point. Pair this node with the `Float4` substance data type.

**Note**
This node is fine to use with every substance data type, `Float1` through `Float4` and `Integer1` through `Integer4`. That said, when the input parameter carries fewer dimensions, the surplus dimensions go unused.
And if the input parameter is an `integer` type, whatever numbers you give are rounded down to the closest whole value (for instance, `4.7` becomes `4`). So setting a `Float4` from a 50% gray opaque color yields (`0.5`, `0.5`, `0.5`, `1.0`), whereas setting an `Integer4` from that same color yields (`0`, `0`, `0`, `1`).

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to modify. |
| Input Name | String | The name of the input parameter to set. |
| Color | Color | The new value to specify. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Set Input Number

### Set Input Number

Assigns a number to an input parameter's value. The substance data types it's meant for are `Float1` and `Integer1`.

Should the input parameter be an integer type, whatever numbers you supply are rounded down to the nearest whole value — `4.7`, for example, resolves to `4`.

**Note**
This node is fine to use with every substance data type, `Float1` through `Float4` and `Integer1` through `Integer4`. That said, when the input parameter carries extra dimensions, those dimensions are given a value of `0`.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to modify. |
| Input Name | String | The name of the input parameter to set. |
| Number | Number | The new value to apply. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Set Input String

### Set Input String

Assigns either a string or an image as an input parameter's value.

When the input parameter is a `string` type, this node sets the text the procedural material uses; when it's an `image` type, it sets the path name of the image file the procedural material draws on.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to modify. |
| Input Name | String | The name of the input parameter to set. |
| String | String | The new value to apply. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Set Input Vector2

### Set Input Vector2

Assigns a Vector2 to an input parameter's value. The substance data types it's meant for are `Float2` and `Integer2`.

Should the input parameter be an `integer` type, whatever numbers you supply are rounded down to the nearest whole value — `4.7`, for example, resolves to `4`.

**Note**
This node is fine to use with every substance data type, `Float1` through `Float4` and `Integer1` through `Integer4`. That said, when the input parameter carries fewer dimensions, the surplus dimensions go unused, and when it carries more, those extra dimensions are given a value of `0`.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to modify. |
| Input Name | String | The name of the input parameter to set. |
| Vector2 | Vector2 | The new value to apply. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Set Input Vector3

### Set Input Vector3

Assigns a Vector3 to an input parameter's value. The substance data types it's meant for are `Float3` and `Integer3`.

Should the input parameter be an `integer` type, whatever numbers you supply are rounded down to the nearest whole value — `4.7`, for example, resolves to `4`.

**Note**
This node is fine to use with every substance data type, `Float1` through `Float4` and `Integer1` through `Integer4`. That said, when the input parameter carries fewer dimensions, the surplus dimensions go unused, and when it carries more, those extra dimensions are given a value of `0`.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to modify. |
| Input Name | String | The name of the input parameter to set. |
| Vector3 | Vector3 | The new value to apply. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Set Input Vector4

### Set Input Vector4

Assigns a Vector4 to an input parameter's value. The substance data types it's meant for are `Float4` and `Integer4`.

Should the input parameter be an `integer` type, whatever numbers you supply are rounded down to the nearest whole value — `4.7`, for example, resolves to `4`.

**Note**
This node is fine to use with every substance data type, `Float1` through `Float4` and `Integer1` through `Integer4`. That said, when the input parameter carries fewer dimensions, the surplus dimensions go unused.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Procedural Material | Procedural material | The procedural material to modify. |
| Input Name | String | The name of the input parameter to set. |
| Vector4 | Vector4 | The new value to specify. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Set Skybox Material

### Set Skybox Material

Puts a chosen material on the skybox to change how the sky looks. Whatever you choose has to be a skybox material.

For more information, see Creating Static Skyboxes.

**Contents**
+ Input
+ Outputs

### Input

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material | Material | Material to specify. The material must be a skybox material. |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Common\.Cloud Shader

### Common.Cloud Shader

Only [common clouds](component-sky-cloud.md) make use of the Common.Cloud shader. It applies per-vertex gradient lighting, factoring in where the sun, the cloud, and the viewer sit. The gradient lighting blends from a bright color, derived from the HDR Sun color multiplier, to a dark color, derived from the HDR Sky color multiplier. On top of that, rim lighting is added per pixel so the light scattering shows through when you look at clouds backlit by the sun.

To fade in and out smoothly at the near and far clipping planes, common clouds rely on soft clipping. That keeps distant rendering artifacts away and stops flickering as cloud particles cross into and out of the view cone close to the camera during a flythrough. Clouds also blend gently against solid scene geometry.

For this shader, the default **Diffuse** texture map is `cumulus_01.dds`, which holds images of cloud particles.

![[Default diffuse texture map for the common cloud shader]]

![[Example image of default diffuse texture map for the common cloud shader.]]

### Shader Parameters

**CloudAngularAtten**
Sets the rim-lighting angular attenuation factor. As the value drops, the rim-lighting effect on clouds that (partly) sit in front of the sun spreads out more from the viewer's vantage point.
Valid values: `1` to `100`
Default value: `30`

**Example**
The examples below show a cloud at angular attenuation `20` and `100`.

![[Example clouds with angular attenuation.]]

**CloudBacklightingScale**
Sets the scaling applied to rim lighting. Raising the value makes cloud edges glow more.
Valid values: `0` to `5`
Default value: `1`

**Example**
The examples below show a cloud at backlighting scale `0` and `5`.

![[Example clouds with backlighting.]]

**CloudOutlineSlope**
Sets the slope of the ramp function that fades rim lighting in. Larger values make the transitions sharper.
Valid values: `0` to `20`
Default value: `1`

**Example**
The examples below show a cloud at outline slope `0` and `20`.

![[Example clouds with the cloud outline slope.]]

**CloudOutlineThreshold**
Sets the cloud opacity threshold under which rim lighting kicks in. Raising the threshold pushes the rim lighting further inward.
Valid values: `0.0` to `1.0`
Default value: `0.4`

**Example**
The examples below show a cloud at outline threshold `0.0` and `1.0`.

![[Example clouds with the cloud outline threshold.]]

**HDRBrightnessAdjust**
Governs how bright clouds appear in high dynamic range (HDR) image format compared with low dynamic range (LDR) image format.
Default value: `1`

## DistanceClouds Shader

### DistanceClouds Shader

DistanceClouds is a purpose-built shader meant for 2D clouds set off in the far distance.

### Shader Parameters

**Alpha Multiplier**
Alpha multiplier for cloud texture.
For this parameter to apply, the **Advance distance clouds** shader generation parameter must be enabled.
Default value: 1

**AlphaSaturation**
Governs how saturated the cloud alpha is when blending clouds into the sky. The higher the value, the more the less-opaque regions of the cloud texture fade away.
By setting up several materials with their own **AlphaSaturation** values, you can reuse a single texture to get clouds that look a little different.
This parameter has no effect when the **Simple distance clouds** shader generation parameter is enabled.
Default value: 2

**Attenuation**
Governs how heavily sunlight loses strength as it passes through the distance cloud. Light attenuation is worked out per pixel.
Use **Attenuation** to mix between the present sun color and the sky color. Higher attenuation values bring out cloud self-shadowing (for instance, on dense cloud layers).
This parameter is in effect when no Shader Generation parameter is enabled.
Default value: 0.6

**Cloud Height**
Sets how high the cloud layer sits.
For this parameter to apply, the **Advanced distance clouds** shader generation parameter must be enabled.
Default value: 0.3

**Density Sky**
Sets the cloud density applied to sky light scattering.
For this parameter to apply, the **Advanced distance clouds** shader generation parameter must be enabled.
Default value: 4.5

**Density Sun**
Sets the cloud density applied to sunlight scattering.
For this parameter to apply, the **Advanced distance clouds** shader generation parameter must be enabled.
Default value: 1.5

**Exposure**
Sets the exposure amount used to bring **HDR** to an **LDR** cloud texture.
For this parameter to apply, the **Simple distance clouds** shader generation parameter must be enabled.
Default value: 1

**Opacity**
Sets the cloud's opacity modifier.
For this parameter to apply, the **Simple distance clouds** shader generation parameter must be enabled.
Default value: 1

**SkyColorMultiplier**
A multiplier applied to the sky color set for the current time of day.
The pixel shader then uses the outcome to blend sun and sky color via the computed light attenuation value.
This parameter is in effect when no shader generation parameter is enabled.
Default value: 1.5

**StepSize**
Governs the speed at which the cloud texture (density) is stepped through to work out per-pixel light attenuation.
That, in turn, shapes how the gradient looks. Higher values yield smoother, less abrupt gradients, though they can also cause unnatural gradient shifts across the time of day.
This parameter is in effect when no shader generation parameter is enabled.
Default value: 0.004

**SunColorMultiplier**
A multiplier applied to the sun color set for the current time of day. The pixel shader then uses the outcome to blend sun and sky color via the computed light attenuation value.
This parameter is in effect when no shader generation parameter is enabled.
Default value: 4

### Shader Generation Parameters

**Simple distance clouds**
Turns on distance clouds that skip volumetric shading math.

**Advanced distance clouds**
Turns on distance clouds with more precise shading math.

## Fur Shader

### Fur Shader

Lumberyard's **Fur** shader draws fur in real time. Apply it to any mesh and dial in its properties to shape how the fur looks and acts.

**Topics**
+ [Fur Combing](shader-ref-fur-combing.md)
+ [Fur Features](shader-ref-fur-features.md)
+ [Material Settings](shader-ref-fur-materialsettings.md)
+ [Fur Console Variables](shader-ref-fur-consolevariables.md)
+ [Maya – Fur Previsualization](shader-ref-fur-previzmaya.md)
+ [3DSMax – Fur Previsualization](shader-ref-fur-previz3dsmax.md)

To work with the fur shader, make a new material, pick **Fur** from the **Shader** drop-down, and apply that material to your mesh object.

![[Creating a new fur shader material to apply to your mesh object.]]

Define where fur shows up, how it bunches, and how much strands vary across a mesh by setting a [Fur Heightmap](shader-ref-fur-materialsettings.md). A fur heightmap is a grayscale texture like the one pictured below.

![[Example fur heightmap texture.]]

Wherever a UV is brighter, the fur grows longer at that spot. Under **Shader Params**, change **Fur Length (cm)** to set the fur's length. The image below shows objects at various fur lengths.

![[Example fur material shaders with varying fur lengths.]]

## Fur Combing

### Fur Combing

Any mesh can take fur. That said, authoring meshes with fur in mind gives you a more deliberate result.

![[Example of applying shader generation parameters to a mesh object.]]

For fur combing, turn on **Fur Color Data** under **Shader Generation Params**. Once it's on, the engine reads the mesh's vertex color to drive both the fur's direction and its length. The RGB channels map to an XYZ combing direction, while the alpha channel scales fur length.

Take a material whose vertex color is `1`, `0.5`, `0.5`, `0.25` (X, Y, Z, alpha) as an example. Those values comb the fur toward positive X. With alpha at `0.25`, the fur at that vertex grows to one fourth of whatever the material's **Fur Length (cm)** specifies.

For [Maya](shader-ref-fur-previzmaya.md) and [3DSMax](shader-ref-fur-previz3dsmax.md), Lumberyard ships shaders that make assigning vertex color data on your mesh easier.

To find out how to use these shaders, refer to the topics below:
+ [Maya – Fur Previsualization](shader-ref-fur-previzmaya.md)
+ [3DSMax – Fur Previsualization](shader-ref-fur-previz3dsmax.md)

## Fur Console Variables

### Fur Console Variables

****

| Console Variable Name | Value Range | Description |
| --- | --- | --- |
| r_Fur | [0,2] | Specifies how fur draws: [[See the AWS documentation website for more details]] |
| r_FurDebug | [0,8] | Toggles various visual debug information for fur rendering: [[See the AWS documentation website for more details]] |
| r_FurDebugOneShell | [0, ∞ ) | When the given shell number is present, draws that shell alone, for extra fur-rendering debugging. |
| r_FurFinPass | [0,1] | Toggles whether an opaque, alpha-tested silhouette fin pass is drawn for fur rendering. |
| r_FurFinShadowPass | [0,1] | Toggles whether alpha-tested silhouette fins are drawn during shadow passes. |
| r_FurMaxViewDist | [0.0, ∞ ) | Sets the farthest distance at which fur shells still get drawn. |
| r_FurMovementBendingBias | [0.0, 1.0] | Sets the motion bending bias for fur. The nearer to 0, the stronger the fur's motion bending appears. |
| r_FurShellPassCount | [0, ∞ ) | Largest number of fur shell passes drawn per object. |
| r_FurShowBending | [0, 1] | While on, draws debug lines that show the normals and fur combing vectors over a mesh. |

## Fur Features

### Fur Features

Drawing on assorted [Fur Material Settings](shader-ref-fur-materialsettings.md) and [Fur Console Variables](shader-ref-fur-consolevariables.md), the fur shader lends your furry entities believable highlights, dynamic shadows, reactive motion, and a good deal more.

**Topics**
+ [Anisotropic Specular Highlights](#shader-ref-fur-features-highlights)
+ [Subsurface Scattering](#shader-ref-fur-features-subsurface)
+ [Simulated Self-Shadowing](#shader-ref-fur-features-simulated)
+ [Fur in Shadows](#shader-ref-fur-features-shadows)
+ [Bending](shader-ref-fur-features-bending.md)
+ [Motion Bending](shader-ref-fur-features-bending-motion.md)
+ [Level of Detail](shader-ref-fur-features-levelofdetail.md)

### Anisotropic Specular Highlights

When a mesh supplies [fur combing](shader-ref-fur-combing.md) data, anisotropic specular highlights become available. The feature produces highlights that look "banded" running crosswise to the fur strands. Look at how the green light's highlight bands across the bear's fur.

![[Example anisotropic highlights for fur rendering.]]

Where the mesh vertex color sets fur length to `0`, no anisotropic highlights appear. So fur-free regions such as a nose, mouth, or claws get isotropic (hotspot) highlights rather than the banded, anisotropic kind.

![[Example fur shader reference for non-furry areas.]]

### Subsurface Scattering

Around the fur's silhouette edges, where there's less inscattering and absorption, the fur shader mimics subsurface scattering. The upshot is a glow whenever the fur is backlit. Tune the feature through the material parameters **SSS Strength** and **SSS Falloff**.

![[Example of subsurface scattering for fur rendering.]]

### Simulated Self-Shadowing

For the look of fur shadowing itself, you can assign a blend color or a blend layer. Do this by turning on **Fur Blendlayer** or **Fur Blend color**. With both on, only **Fur Blendlayer** applies. Then pick the color with the **Fur Self Shadowing Color** property. That value gets interpolated with the default diffuse texture, with self-shadowing intensifying toward the mesh surface.

The image below shows a furry sphere with no self-shadowing (1), the same sphere using fur blend color (2), and once more with fur blendlayer (3).

![[Example furry sphere without shadowing, fur blend color, and blendlayer.]]

Change how fast the interpolation runs through the material parameter **Fur Self Shadowing Bias**.

![[Example adjusting interpolation speed with the Fur Self Shadowing Bias parameter.]]

### Fur in Shadows

A shadow cast by fur sharpens the silhouette. Without fur casting a shadow, you'd just see a smooth edge on whatever structure the fur sits over. The image below shows the bear's fur shadow on the wall.

![[Example fur in shadows.]]

Shadow passes can include fur, wind-driven bending and all. In those passes the fur is alpha-tested.

Adjust this through the material parameter **Fur Fins Alpha Test**.

You can also switch on fur in shadows with the console variable `r_furfinshadowpass`.

## Bending

### Bending

Beyond combing fur by vertex normal, Lumberyard offers three further bending types: **Wind Bending**, **Gravity Bending**, and **Motion Bending**. Govern how strong the bending is through the [Material Parameter](shader-ref-fur-materialsettings.md) **Stiffness**, which sets how strongly the fur resists changing.

### Gravity Bending

Tune gravity bending through the [shader parameter](shader-ref-fur-materialsettings.md) **Fur Maximum Gravity**. Gravity weighs in most where the fur points away from the world's surface, and it pulls harder on the tips of the fur pieces.

For instance, the image below shows a fur ball under very little gravity. The next image shows that same fur ball with a higher maximum gravity.

![[Example fur sphere with high maximum gravity applied.]]

![[Example fur object with low gravity applied.]]

## Motion Bending

### Motion Bending

Whenever a furry entity's transform shifts — its position, rotation, or scale — motion bending happens. The fur trails the motion by a moment, then catches up shortly after. Tune this across the board with the [console variable](shader-ref-fur-consolevariables.md) `r_FurMovementBendingBias`.

![[Example console variable rendering for fur movement.]]

## Wind Bending

### Wind Bending

Switch on the [Shader Generation Parameter](shader-ref-fur-materialsettings.md) **Wind bending** to observe wind acting on the fur's movement. Tune **WindFrequency**, **WindPhase**, and **WindScale ** through the [shader parameter](shader-ref-fur-materialsettings.md) settings to dictate how the wind affects the fur. How much wind reaches the fur also rides on the local wind at the entity's position, gauged from both global wind and wind areas.

![[Example wind bending affects for fur rendering.]]

## Level of Detail

### Level of Detail

Level of detail for fur rendering borrows much of its machinery from mesh level of detail.

With fur, the count of shell passes drawn drops off with distance. Cap the number of passes through the [console variable](shader-ref-fur-consolevariables.md) `r_FurShellPassCount`.

Where the shell-pass reduction kicks in depends on the mesh. That start distance comes from the mesh's **View distance multiplier** and **LOD distance ratio** parameters. Both live in the **Options** section of the [**Entity Inspector**](component-entity-inspector.md) for a given [mesh](component-static-mesh.md) or [skinned mesh](component-static-mesh.md). The cutoff distance, past which no fur shells draw at all, comes from the [console variable](shader-ref-fur-consolevariables.md) `r_FurMaxViewDist`.
