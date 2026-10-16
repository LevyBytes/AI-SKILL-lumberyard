# HumanSkin Shader: HumanSkin Shader, Shader Parameters, Shader Generation Parameters

<a id="source-humanskin-shader"></a> <a id="source-humanskin-shader-1"></a> <a id="source-shader-parameters-1"></a> <a id="source-shader-generation-parameters-1"></a>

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
