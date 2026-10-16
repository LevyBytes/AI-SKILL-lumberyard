# LightBeam Shader

<a id="source-lightbeam-shader-particleimposter-shader-scopes-shader-sky-shader-"></a> <a id="source-overview"></a> <a id="source-lightbeam-shader"></a> <a id="source-lightbeam-shader-1"></a> <a id="source-shader-parameters"></a> <a id="source-shader-generation-parameters"></a>

Fog-like volumetric and atmospheric effects for light beams come from the LightBeam shader. It works only on light entities. To put it to use, make a Projector Light component and drop the shader into the material slot.

### Shader Parameters

**Fade Distance**
Sets the distance over which the effect should fade in and out.
For this parameter to apply, the **Use Falloff** shader generation parameter must be enabled.
Default value: 200

**Fade Scale**
Scales how much fading happens at the set distance.
For this parameter to apply, the **Use Falloff** shader generation parameter must be enabled.
Default value: 100

**Global Density**
Governs how thick or dense the fog effect is.
Default value: 1

**Jitter Scale**
Governs how much the shadow jitters. Use it to smooth shadow artifacts, trading away some shadow accuracy.
Default value: 10

**Noise Contrast**
Sets the contrast level of the noise effect.
For this parameter to apply, the **Noise map** shader generation parameter must be enabled.
Default value: 1

**Noise Coord Scale**
Scales the noise. Applies across shadow and projector UVs.
For this parameter to apply, the **Noise map** shader generation parameter must be enabled.
Default value: 0.005

**Noise Dir X**
Sets how the noise travels along the x-axis.
For this parameter to apply, the **Noise map** shader generation parameter must be enabled.
Default value: 1

**Noise Dir Y**
Sets how the noise travels along the y-axis.
For this parameter to apply, the **Noise map** shader generation parameter must be enabled.
Default value: 0

**Noise Dir Z**
Sets how the noise travels along the z-axis.
For this parameter to apply, the **Noise map** shader generation parameter must be enabled.
Default value: 0

**Noise Speed**
Governs how fast the noise travels.
For this parameter to apply, the **Noise map** shader generation parameter must be enabled.
Default value: 5

### Shader Generation Parameters

**Noise map**
Turns on a 3D, procedurally-generated noise map.

**Use Falloff**
Activates the **Fade**-type shader parameters for tuning the visual fall-off.

**Extra Sampling**
Cuts aliasing at the cost of slightly pricier rendering.
