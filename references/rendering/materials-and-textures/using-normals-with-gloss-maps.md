# Using Normals with Gloss Maps: Using Normals with Gloss Maps

<a id="source-using-normals-with-gloss-maps"></a> <a id="source-using-normals-with-gloss-maps-1"></a>

For most materials it pays to author a gloss map alongside a normal map, because together they pour a lot of variety into the shading. Gloss and normal maps are closely coupled: a normal map's high-frequency detail can itself register as roughness. Where they differ is scale — gloss describes the material's microscale roughness, whereas the normal map carries macro-scale bumpiness. Handle gloss maps just as you handle diffuse maps.

The Gloss map's home is always the Normal map's Alpha channel, and that stays true even where a specular map drives metals and metal-embedded surfaces.

Choose the **NormalMapWithGlossInAlpha_highQ** preset, and the Resource Compiler automatically tunes that alpha-stored gloss against the normal variance, lowering gloss anywhere the normals turn very bumpy. That adjustment does a great deal to suppress shimmering and sparkling highlight artifacts.

Lumberyard works with DDNA textures — plain DDN textures augmented by a Gloss map sitting in the normal map's alpha channel. For the Resource Compiler to read such a texture correctly, name its file with the `_ddna.dds` suffix rather than `_ddn.dds`.
