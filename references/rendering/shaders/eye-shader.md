# Eye Shader: Eye Shader, Shader Parameters, Shader Generation Parameters

<a id="source-eye-shader"></a> <a id="source-eye-shader-1"></a> <a id="source-shader-parameters"></a> <a id="source-shader-generation-parameters"></a>

For rendering lifelike eyes, the Eye shader accounts for the sclera, cornea, iris, and eye-moisture properties.

### Shader Parameters

**Cornea Refraction**
Governs, and can animate, the size of the pupil.
Default value: 0.01

**Cornea Smoothness**
Governs how glossy the cornea reflections are.
At the default, you get smaller, sharper highlights that read as more realistic.
Default value: 1

**Indirect bounce color**
Sets how much color bounces in indirectly. Does nothing while the Physically Based Shading (PBR) model is in use.
Default value: 136,136,136

**Iris Color**
Adjusts the iris color while leaving the eye white untouched.
**Iris Color** lets you vary the eyes between characters that share one texture.
Default value: 187,187,187

**Iris Depth**
Mimics the iris's real form, given that the in-game mesh is shaped like a sphere.
Default value: 0.005

**Iris Shadowing**
Governs iris self-shadowing, which further mimics the iris's real form.
Only sunlight drives this effect; other light sources have no bearing on it.
Default value: 5

**Iris SSS**
Governs how much subsurface scattering (SSS) the iris gets, which softens the shadows. Higher values blur the shading further.
Default value: 0.6

**Sclera SSS**
Governs how much subsurface scattering (SSS) the eye whites get, which softens the shadows. Higher values blur the shading further.
Default value: 0.4

**Depth bias scale**
Sets the overlay mesh's depth bias so it doesn't clip into the eyes.
For this parameter to apply, the **Specular overlay** shader generation parameter must be enabled.
Default value:

**Diffuse occlusion strength**
Governs how strong the occlusion effect on the eyes is.
For this parameter to apply, the **Ambient occlusion overlay** shader generation parameter must be enabled.
Default value: 1

**Specular occlusion strength**
Governs how strong the occlusion effect is on the eyes' specular highlights.
For this parameter to apply, the **Ambient occlusion overlay** shader generation parameter must be enabled.
Default value: 1

### Shader Generation Parameters

**Environment map**
Turns on the environment map as its own separate texture.
When the blending cube map feature isn't used, **Environment map** has to be on and **nearest_cubemap** has to be assigned for the texture's environment.

**Ambient occlusion overlay**
Turns on ambient occlusion overlay rendering.
This has to be on to use the occlusion mesh laid over the eye. That mesh lends the eyes more natural shadowing and ties them into the head.

**Specular overlay**
Turns on the eye water mesh.
