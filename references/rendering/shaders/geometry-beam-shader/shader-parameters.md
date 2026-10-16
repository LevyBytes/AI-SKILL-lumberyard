# GeometryBeam Shader: GeometryBeam Shader, Shader Parameters

<a id="source-geometrybeam-shader"></a> <a id="source-geometrybeam-shader-1"></a> <a id="source-shader-parameters-1"></a>

Reach for the GeometryBeam shader when you want volumetric light beams carrying dust and turbulence effects.

### Shader Parameters

**Ambience strength**
Governs the overall strength of the beam effect.
Default value: 0.12

**Base UV scale**
Governs how the object's base UV mapping is scaled or tiled.
Default value: 1

**Brightness**
Governs the beam effect's overall brightness.
Default value: 1

**Dust anim speed**
Governs how fast the dust turbulence effect animates, as set by the Specular texture map.
For this parameter to apply, the **Dust Turbulence** shader generation parameter must be enabled.
Default value: 1

**Dust UV rotation**
Alters how the dust turbulence effect is rotated, as set by the Specular texture map.
For this parameter to apply, the **Dust Turbulence** shader generation parameter must be enabled.
Default value: 0

**Dust UV scale**
Sets how the UV mapping for the dust turbulence effect is scaled or tiled, as set by the Specular texture map.
For this parameter to apply, the **Dust Turbulence** shader generation parameter must be enabled.
Default value: 0.6

**End color**
Sets the gradient's end color along the U axis.
Default value: 255,255,255

**Soft intersection factor**
Governs how soft the surface looks where it meets other opaque scene geometry.
Default value: 1

**Start color**
Sets the gradient's start color along the U axis.
Default value: 255,255,255

**Turbulence tiling**
Scales turbulence up, as set by the **Bumpmap** texture map.
For this parameter to apply, the **Dust Turbulence** shader generation parameter must be enabled.
Default value: 1

**Turbulence visibility**
Governs how visible the turbulence is, as set by the bump map texture map.
For this parameter to apply, the **Dust Turbulence** shader generation parameter must be enabled.
Default value: 0.55

**UV vignetting**
Lays a vignetting effect over the edges of the UV map.
For this parameter to apply, the **UV Vignetting** shader generation parameter must be enabled.
Default value: 4

**Vertex alpha fading**
When you fade the edges out via vertex alpha, this slider governs the interpolation curve.
Default value: 0.55

**View dependency factor**
Sets how beams fade in and out based on the camera-facing angle.
A higher value keeps the beam visible longer even when it's nearly 90° to the camera. With smaller values the beam starts to disappear.
Default value: 2

**Volumetric scale**
Governs the volumetric features when shadow receiving is on. It likewise alters the soft shadow radius.
For this parameter to apply, the **Receive Shadows** shader generation parameter must be enabled.
Default value: 0.7
