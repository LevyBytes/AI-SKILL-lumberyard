# Particles Shader: Shader Generation Parameters

<a id="source-shader-generation-parameters-3"></a>

**Refraction**
Turns on using a bump-map texture as the displacement that drives refraction.

**Refraction Tinting**
Turns on using a color texture to tint the refraction.

**Screen space deformation**
With this on, the **Refraction Normal** texture map slot also opens up under **Texture Maps**.

**Deformation**
With this on, the **Deformation Normal** texture map slot also opens up under **Texture Maps**.

**Color lookup**
Turns on using the color lookup map to apply color lookup. With it on, the **Color Lookup Map** texture map slot also opens up under **Texture Maps**.

**Specular Lighting**
Turns on computing specular lighting alongside diffuse lighting.

**Depth Fixup**
Turns on writing depth for depth of field and post processing.


Prerequisites: [owning Particles Shader context](shader-parameters.md).
