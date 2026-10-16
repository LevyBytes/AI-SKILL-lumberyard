# Scopes Shader: Scopes Shader, Shader Parameters, Shader Generation Parameters

<a id="source-scopes-shader"></a> <a id="source-scopes-shader-1"></a> <a id="source-shader-parameters-1"></a> <a id="source-shader-generation-parameters-1"></a>

Optical effects for binoculars, telescopes, and weapon sight scopes are what the Scopes shader renders.

### Shader Parameters

**Fake glow amount**
Sets how much fake glow there is.
For this parameter to apply, the **Reflex sight new** shader generation parameter must be enabled.
Default value: 0.25

**Fresnel Bias**
Sets how much fresnel bias there is.
For this parameter to apply, the **Scope zoomed refraction** shader generation parameter must be enabled.
Default value: 1

**Fresnel Scale**
Sets how much fresnel scaling there is.
For this parameter to apply, the **Scope zoomed refraction** shader generation parameter must be enabled.
Default value: 1

**Hologram depth**
Sets the hologram's depth.
For this parameter to apply, the **Use halo sight depth** shader generation parameter must be enabled.
Default value: 2

**Holographic noise scale**
Sets the holographic noise scale.
For this parameter to apply, the **Reflex sight new** shader generation parameter must be enabled.
Default value: 0

**Noise bias**
Sets the noise bias.
For this parameter to apply, the **Reflex sight new** shader generation parameter must be enabled.
Default value: 1

**Noise scale**
Sets the noise scale.
Default value: 0.75

**Object space UV usage**
Sets how much object space gets used.
Default value: 0

**Refraction Bump Scale**
Sets how much the refraction bumpiness scales.
Default value: 0

**Scope color multiplier**
Sets the scope color multiplier.
Default value: 160

**Scope scale**
Sets the scope scale.
Default value: 4

### Shader Generation Parameters

**Reflex sight**
Use for reflex-style weapon sights. With it on, the **Diffuse** texture map slot under **Texture Maps** also opens up.

**Reflex sight new**
Use for the newer reflex-style weapon sights. With it on, the **Diffuse** texture map slot under **Texture Maps** also opens up.

**Scope zoomed refraction**
Use to generate light refraction effects on zoomed-in scopes.

**Use halo sight depth**
Used on holographic-style weapon sights that carry a depth-field modifier.

**Thermal vision scope**
Use to generate thermal color effects on night-use scopes.
