# Glass Shader: Glass Shader, Shader Parameters

<a id="source-glass-shader"></a> <a id="source-glass-shader-1"></a> <a id="source-shader-parameters"></a>

For windows and other glass objects, the Glass shader handles refractive, tint, fog, and cracking effects on both breakable and non-breakable glass. If non-refractive effects on non-breakable glass are all you need, reach for the [Illum Shader](../illum-shader/shader-parameters.md) instead.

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
