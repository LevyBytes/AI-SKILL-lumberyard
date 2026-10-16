# Material Settings: Material Settings, 3Dsmax Fur Previsualization, Maya Fur Previsualization, Glass Shader ..., Overview, Material Settings

<a id="source-material-settings-3dsmax-fur-previsualization-maya-fur-previsualization-glass-shader-"></a> <a id="source-overview"></a> <a id="source-material-settings"></a> <a id="source-material-settings-1"></a>

Fur material parameters let you dial in exactly how the fur looks.

These textures are supported for fur rendering:

****

| Parameter Name | Description |
| --- | --- |
| Diffuse | The texture used for the mesh. |
| Normal Map | Adjustments for per-vertex normals. Note that a busy normal map may reduce the appearance of anisotropic specular highlights, as the normals do not align across the mesh as well. |
| Specular | Specularity of the mesh. |
| Fur Heightmap | A grayscale texture that specifies how fur fades out at different frequencies over the mesh. Without this texture, fur appears blurry and without definition to strands. |

Illustration: Example shader parameters for fur rendering. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-fur-materialsettings.md)).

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
