# Working with Gloss Maps: Working with Gloss Maps, Gloss Map Best Practices

<a id="source-working-with-gloss-maps"></a> <a id="source-working-with-gloss-maps-1"></a> <a id="source-gloss-map-best-practices"></a>

What gloss controls is how rough a surface reads: at the low end the surface looks coarse, while toward the high end it becomes smooth and shiny. That roughness drives both how large and how bright specular highlights appear. As a surface grows smoother and glossier, its specular highlight shrinks in size. To honor energy conservation, that smaller highlight reads brighter at the same time.

Gloss maps carry a lot of weight in physically-based shading. Pairing a gloss map with a normal map is a good habit for most materials, since the combination feeds a great deal of variety into the shading. There's a tight link between gloss and normal maps, because the high-frequency detail packed into a normal map can read as roughness too. The distinction is that gloss captures the material's microscale roughness while the normal map handles macro-scale bumpiness. Treat gloss maps the way you would treat diffuse maps.

You always place the Gloss map in the Alpha channel of the Normal map — that holds true even when a specular map is in use for metals and metal-embedded surfaces.

Compared with the older specular mask, gloss mapping does more: gloss drives not only how bright a highlight is but also its size and how sharp reflections come out.

The build order for textures is gloss maps and normal maps first, then diffuse maps afterward. Keep any lighting information out of the diffuse maps.

Storage for the gloss map is always the alpha channel of the normal map. Pick the **NormalMapWithGlossInAlpha_highQ** preset and the Resource Compiler will tune that alpha-channel gloss map against the normal variance on its own, dialing the gloss down wherever normals get very bumpy. That tuning goes a long way toward cutting down on shimmering and sparkling highlight artifacts.

### Gloss Map Best Practices
+ Build variation into the gloss map — not arbitrary noise, but actual placement of where the object really is rougher or smoother.
+ When an object carries the right physical specular color yet shows no specular highlights over the diffuse, the gloss is probably too low; brighten the gloss map to fix it.
+ Unless the Glossiness value sits at 255, the gloss map won't take effect.
+ Pick a specular color value somewhere from 53 to 61 for non-metals, whichever reads best.
+ Metals (and metal parts embedded in non-metals) call for a dedicated specular texture map, with the gloss map living in the alpha channel of the normal map. That gloss map governs the smoothness, reflectivity, and tightness of the specular highlights. With metals the specular color comes from the specular texture map rather than the shader, and because specular color is physically based, set the Specular color value to 255.
