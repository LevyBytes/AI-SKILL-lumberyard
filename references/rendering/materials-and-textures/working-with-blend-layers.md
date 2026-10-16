# Working with Blend Layers: Working with Blend Layers, Shader Generation Parameters, Blend Layer Textures, Blend Layer Parameters

<a id="source-working-with-blend-layers"></a> <a id="source-working-with-blend-layers-1"></a> <a id="source-shader-generation-parameters"></a> <a id="source-blend-layer-textures"></a> <a id="source-blend-layer-parameters"></a>

Picture a blend layer as a material stacked in layers. From a single material you can add a second set of per-pixel functions, among them texture maps, UV tiling and offset, rotation and oscillation animation, a second UV set, diffuse and specular color tinting, smoothness, and blend masking.

Blend layers fold into the Illum and Vegetation shaders, and you switch them on through the blend layer shader generation parameters.

[Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-blend.md)

**Topics**
+ [Shader Generation Parameters](working-with-blend-layers.md#source-shader-generation-parameters)
+ [Blend Layer Textures](working-with-blend-layers.md)
+ [Blend Layer Parameters](working-with-blend-layers.md)

### Shader Generation Parameters

The parameters below are available for generating shaders.

**Blend layer**
Switches on the texture inputs and parameters belonging to the blend layer.

**Use UV set 2 for blend layers maps**
Draws on a second UV channel, when one exists, for the second layer.

### Blend Layer Textures

The parameters below apply to your blend layer textures.

**Second Height Map**
The blend layer's displacement map (grayscale)

**Second Diffuse Map**
The blend layer's diffuse map (RGB)

**Second Normal Map**
The blend layer's normal map, with the second layer's gloss map held in the alpha (RGBA)

**Second Specular Map**
The blend layer's specular map (RGB)

**Blend Map**
The map that blends the first and second layers together (grayscale)

### Blend Layer Parameters

The parameters below apply to your blend layer.

**Blend Factor**
Control visibility of the blend layer, with a bias toward black or white
Valid values: 0 – 16

**Blend Falloff**
Control the fall off of the blend range
Valid values: 0.1 – 128

**Blend Layer 2 Tiling**
Control tiling of the second blend layer
Valid values: 0 – 20
Default: 1

**Blend Layer 2 Diffuse (Tint)**
Base color tint for the second layer (RGB)
Valid values: 0 – 255

**Blend Layer 2 Smoothness**
Sharpness of specular reflection for the second layer
Valid values: 0 – 255
Default: 10

**Blend Layer 2 Specular**
Reflective brightness and color for the second layer (RGB)
Valid values: 0 – 255

**Blend Mask Tiling**
Control tiling of the blend map
Valid values: 0.05 – 20
Default: 1
