# Using Blend Layers for Parallax Mapping: Using Blend Layers for Parallax Mapping

<a id="source-using-blend-layers-for-parallax-mapping"></a> <a id="source-using-blend-layers-for-parallax-mapping-1"></a>

Blend layers are an option for parallax mapping. With either POM or OBM, assign the diffuse and normal map the usual way. As long as the [Applying Parallax Occlusion Mapping (POM)](applying-parallax-occlusion-mapping-pom.md) procedure has been done first, the `_disp` texture loads on its own.

For a second blend layer, the diffuse map drops into the **Custom** texture map slot, the normal map goes into the **[1] Custom** slot, and the height map sits in the **SubSurface** slot.

**To use a blend layer for parallax mapping**

1. Finish the [Applying Parallax Occlusion Mapping (POM)](applying-parallax-occlusion-mapping-pom.md) procedure.

1. Beneath **Shader Generation Params**, enable **Parallax occlusion mapping** and **Blendlayer**.

1. Beneath **Texture Maps**, position the maps like so:

1. Drop the height map into **Second Height Map**.

1. Drop the height map into **Second Diffuse Map**.

1. Drop the height map into **Second Bump Map**.

1. Beneath **Shader Params**, tune the parameter values to taste.
