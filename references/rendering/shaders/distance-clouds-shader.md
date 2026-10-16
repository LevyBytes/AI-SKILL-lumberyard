# DistanceClouds Shader: DistanceClouds Shader, Shader Parameters, Shader Generation Parameters

<a id="source-distanceclouds-shader"></a> <a id="source-distanceclouds-shader-1"></a> <a id="source-shader-parameters-1"></a> <a id="source-shader-generation-parameters"></a>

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
