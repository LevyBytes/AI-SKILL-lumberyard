# Particles Shader: Particles Shader, Shader Parameters

<a id="source-particles-shader"></a> <a id="source-particles-shader-1"></a> <a id="source-shader-parameters-3"></a>

Reach for the Particles shader to draw particle effects — fire, smoke, lightning, sparks, and fog — that light does affect, and which therefore cast shadows and produce reflections.

### Shader Parameters

**Color lookup amplitude**
Sets the color lookup's brightness and multiplier.
For this parameter to apply, the **Color lookup** shader generation parameter must be enabled.
Default value: 1

**Color lookup color phase**
Sets which per-color phase to use.
For this parameter to apply, the **Color lookup** shader generation parameter must be enabled.
Default value: 1

**Global Illumination Amount**
Sets how much global illumination applies.
Default value: 1

**Perturbation amount**
Governs how much deformation is used.
For this parameter to apply, the **Screen space deformation** shader generation parameter must be enabled.
Default value: 0.01

**Perturbation anim speed**
Governs the animation translation speed and frequency applied to the deformation map.
For this parameter to apply, the **Screen space deformation** shader generation parameter must be enabled.
Default value: 0.05

**Perturbation tiling**
Governs how much the deformation tiles.
For this parameter to apply, the **Screen space deformation** shader generation parameter must be enabled.
Default value: 0.5

**Deform amount**
Governs the deformation multiplier.
For this parameter to apply, the **Deformation** shader generation parameter must be enabled.
Default value: 0

**Deform anim speed**
Governs the deformation animation's translation speed and frequency.
For this parameter to apply, the **Deformation** shader generation parameter must be enabled.
Default value: 0

**Deform tiling**
Governs how the deformation tiles.
For this parameter to apply, the **Deformation** shader generation parameter must be enabled.
Default value: 0.1

**Refraction Bump Scale**
Sets the refraction bump scale.
For this parameter to apply, the **Refraction** shader generation parameter must be enabled.
Valid value range: 0 - 2.0
Default value: 0.1

**Soft particles scale**
Governs the softness of soft-particle intersections, for sharper or softer ones.
Default value: 1

**Threshold for writing depth**
Sets the depth-writing threshold.
For this parameter to apply, the **Depth Fixup** shader generation parameter must be enabled.
Default value: 0.05
