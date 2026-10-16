# Texture Map Types: Texture Map Types

<a id="source-texture-map-types"></a> <a id="source-texture-map-types-1"></a>

The Resource Compiler (RC) converts and compiles source texture files into `.DDS` format. When you don't set presets for the source file, the Resource Compiler does the following:
+ Files carrying a _ddn or _bump suffix produce an uncompressed RGBA or U8V8 NormalMap `.DDS` file with height data in the alpha channel.
+ Files with a non-white (below 255) alpha channel produce a DXT3-compressed `.DDS` file.
+ Files lacking an alpha channel produce a DXT1-compressed `.DDS` file.

**Texture Map Types**

| Texture Map | Filename Suffix | Description |
| --- | --- | --- |
| Diffuse map | _diff | Sets an object's main color. |
| Normal map | _ddn | Sets the direction of normals across an object's surface. The RGB normal map records the normal direction for every pixel in the texture. |
| Normal with Gloss map | _ddna | Delivers physically-correct results. DDNA textures are ordinary DDN textures with the gloss map tucked into the Alpha channel. |
| Environment map | N/A | Gives an object a reflective look; this map keeps the picture that bounces off it. |
| Displacement map | _displ | Lends an object more depth and definition when used with tessellations, parallax occlusion mapping (POM), and offset bump mapping (OBM). |
| Detail map | _detail | Brings extra detail to a surface. This texture map acts like a second material layer and isn't affected by the object's mapping. |
| Emittance Multiplier | N/A | Scales the emissive color. |
| Blend (layer) | N/A | Blends several textures with an adjustable mask texture and a vertex alpha. |
