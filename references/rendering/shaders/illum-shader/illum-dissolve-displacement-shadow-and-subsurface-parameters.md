# Illum Shader: Illum dissolve, displacement, shadow and subsurface parameters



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


Prerequisites: [owning Illum Shader context](shader-parameters.md).
