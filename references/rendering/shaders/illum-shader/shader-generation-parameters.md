# Illum Shader: Shader Generation Parameters

<a id="source-shader-generation-parameters-2"></a>

**Detail mapping**
Turns on detail mapping. This option needs a **Detail** map, selectable under the **Texture Maps** heading.

**Use UV set 2 for detail map**
Turns on a second UV channel, where one exists, for the detail map.

**Offset bump mapping**
Turns on offset bump mapping. This option needs a heightmap, selectable for the **Normal Map** option under the **Texture Maps** heading.

**Dissolve FX**
Turns on the dissolve effect. Picking this parameter enables the **Dissolve Noise Map** under **Texture Maps** plus three **Shader Parameters**: **Dissolve Color**, **Dissolve Edge Thickness**, and **Dissolve Percentage**.
Together, these three parameters shape the dissolve effect.
Suppose, for instance, that your **Dissolve Color** is *white*, **Dissolve Edge Thickness** is *0.1*, and **Dissolve Percentage** is *0.5*. Then anywhere on the **Dissolve Noise Map** surface below *0.5* (the **Dissolve Percentage** value) is fully transparent. The band from *0.5* to *0.6* — a span of *0.1* (the **Dissolve Edge Thickness** value) — renders white (the **Dissolve Color** value). From *0.6* to *1.0*, things stay untouched and show the original material.

**Vertex Colors**
Permits fake ambient occlusion. It also lends the model added depth and contrast.
You have to add vertex colors to the geometry in the DCC tool.

**Decal**
Gives a material a decal look once enabled. Decal planes usually sit right up against other geometry.
Use this parameter to head off flickering and [z-fighting](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ly-glos-chap.md#z_fighting) where faces sit close together.

**[Parallax occlusion mapping](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-parallax-blending.md)**
Turns on parallax occlusion mapping. This option needs a heightmap, selectable for the **Normal Map** option under the **Texture Maps** heading.

**Displacement mapping**
Turns on displacement mapping. This option needs a heightmap, selectable for the **Normal Map** option under the **Texture Maps** heading.

**Phong tessellation**
Turns on the rough approximation of smooth surface subdivision.

**PN triangles tessellation**
Turns on the rough approximation of smooth surface subdivision.

**Blendlayer**
Turns on blending of the normal-mapped diffuse layer over the base material.

**Use UV set 2 for [blendlayer](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-blend.md) maps**
Turns on a second UV channel, where one exists, for blend layer texture maps and the blend mask.

**Use UV set 2 for emittance map**
Turns on a second UV channel, where one exists, for the emittance map.

**DetailMap mask in Diffuse alpha**
Turns on the diffuse map alpha for masking detail maps. This option lets you mask the decal using the alpha channel in the RGBA texture map.

**[Silhouette POM](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-maps-parallax-spom.md)**
Turns on parallax occlusion mapping with silhouettes. This option needs a heightmap, selectable for the **Normal Map** option under the **Texture Maps** heading.

**Depth Fixup**
Turns on writing depth for depth of field and postprocessing.

**Specular Antialiasing**
Turns on specular antialiasing. Switch this on for highly glossy highlights on curved surfaces, which are hard to render without specular shimmering and crawling. The feature estimates the subpixel region of the scene across which the specular normal distribution function ought to be filtered, basing that region on each pixel's projected size. The normal distribution function (NDF) within the specular bidirectional reflection distribution function (BRDF) is then filtered over that region, cutting down shimmering, crawling, and other specular aliasing artifacts. The method barely touches GPU performance, holds up temporally, and is compatible with the deferred shading system in Lumberyard. The feature also works alongside normal maps as well as normal-map filtering techniques.

**Occlusion Map**
Turns on support for a single-channel occlusion map. Where one is supplied, indirect light's sway over a surface gets reduced. As each pixel's occlusion is worked out, the map's value takes over whenever it occludes more than the occlusion figured dynamically; failing that, the map goes unused.

**Dynamic Lighting for Transparency**
Transparent materials (those with an alpha under `100`) using this option render through a full lighting pass. That lighting pass draws the object with a forward pass, forcing it to be fully lit under any kind of light. The parameter yields a better visual result while also asking more of the GPU.

Prerequisites: [owning Illum Shader context](shader-parameters.md).
