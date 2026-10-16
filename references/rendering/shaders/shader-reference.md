# Shader Reference: Shader Reference

<a id="source-shader-reference"></a> <a id="source-shader-reference-1"></a>

Lumberyard ships the physically-based rendering (PBR) shaders listed below, which apply real-world physical rules and properties to model how light meets the surface of objects. As a result, game object materials read as realistic in every lighting condition.

**To access a shader**

1. In Lumberyard Editor, click **Tools**, **Material Editor**.

1. From the left tree pane, pick a material to work on.

1. Under **Material Settings**, **Shader**, make your pick.

1. The shader-specific parameters sit under **Shader Params** and the related **Shader Generation Params**.

**Note**
Certain shader parameters only show up once an associated shader generation parameter is turned on. The same holds for some texture map slots (file paths) under **Texture Maps**.

****

| Shader Name | Description |
| --- | --- |
| [Common.Cloud Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-common-cloud.md) | Use to render 3D clouds that use per-vertex gradient lighting and takes sun color, sky color, and viewer position into account. |
| [DistanceClouds Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-distanceclouds.md) | Use to render cheap 2D clouds that are distantly placed in a sky scene. |
| [Eye Shader](eye-shader.md) | Use to render realistic eyes that take sclera, cornea, iris, and eye moisture properties into account. Eyelash rendering is done using the [Hair Shader](hair-shader/shader-parameters.md). |
| [GeometryBeam Shader](geometry-beam-shader/shader-parameters.md) | Use to create volumetric light beams that feature dust and turbulence effects. |
| [Glass Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-glass.md) | Use to render glass surfaces with various refractive, reflective, ripple, tint, and cracking effects. |
| [Hair Shader](hair-shader/shader-parameters.md) | Use to render all hair and fur, imparting different color, stranding, and animation effects. Use to render eyelashes and eyebrows along with the [Eye Shader](eye-shader.md) for realistic eyes. |
| [HumanSkin Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-humanskin.md) | Use to render skin and it's various physical properties including color, oiliness, pores, stubble, and wrinkles. |
| [Illum Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-illum.md) | The most common shader - use to create an extremely wide variety of render effects. |
| [LightBeam Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-lightbeam.md) | Use to create volumetric light beams that feature fog and other atmospheric effects. |
| Monitor Shader | Use to create retro television screen effects such as grain, noise, chroma shift, and interlacing. Useful for in-game displays. |
| NoDraw Shader | Use mainly for physics proxies, this shader does not render selected geometry. |
| [ParticleImposter Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-particleimposter.md) | Use to create particle effects that are not affected by light and hence do not cast shadows or cause reflections. |
| [Particles Shader](particles-shader/shader-parameters.md) | Use to render particle effects for fire, smoke, lightning, sparks, and fog that are affected by light and as such cast shadows and cause reflections. |
| [Sky Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-sky.md) | Use to render cheap static sky (SkyBox) effects. |
| [SkyHDR Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-skyhdr.md) | Use to render realistic dynamic sky effects that change based on time of day in the level. |
| [TemplBeamProc Shader](templ-beam-proc-shader.md) | Use to create cheap fog-like effects for light beams. |
| [Terrain.Layer Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-terrain-layer.md) | Use for painting and blending terrain texture layers in a level. |
| [Vegetation Shader](vegetation-shader/shader-parameters.md) | Use to render trees, bushes, grass, and other vegetation, as well as imparting various bending motion effects. |
| [VolumeObject Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-volumeobject.md) | Use to render various volumetric objects such as clouds, fog, and smoke, and to impart realistic shading and self-shadowing effects. |
| [Water Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-water.md) | Use to render the ocean exclusively, and to impart various reflection, ripple, and foam effects. |
| [Waterfall Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-waterfall.md) | Use to render waterfalls exclusively, and provides layering and tiling, as well as motion effects. |
| [WaterVolume Shader](water-volume-shader/shader-parameters.md) | Use to render volumetric bodies of water including lakes, pools, and rivers, and to impart various reflection, ripple, and foam effects. |
