# Hair Shader: Shader Generation Parameters

<a id="source-shader-generation-parameters-2"></a>

**Vertex Colors**
Turns on vertex colors.

**View Aligned Strands**
Lets the hair strands turn to face the camera on their own.
Since this is a material-wide setting, view-aligned strands add an extra draw call. For more, see the **Strand Width** shader parameter.

**Thin Hair**
For details, see the **Thin Hair Threshold** shader parameter.

**Ambient Cubemap**
Turns on use of the nearest cube map named in the environment map slot for ambient lighting. Keep this on.

**Enforce Tiled Shading**
Makes hair fully subject to tile shading. The effect overrides the global tiled shading settings.
With tiled shading off, a poorly lit scene can leave the hair very dark.
Apply this with care, since tiled shading on hair is usually rather costly.

**Wind bending**
Mimics wind effects. With it on, assorted frequency, phase, and amplitude wind options show up under **Shader Parameters**.


Prerequisites: [owning Hair Shader context](shader-parameters.md).
