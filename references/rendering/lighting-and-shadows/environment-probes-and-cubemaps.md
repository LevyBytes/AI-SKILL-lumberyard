# Environment Probes and Cubemaps: Environment Probes and Cubemaps

<a id="source-environment-probes-and-cubemaps"></a> <a id="source-environment-probes-and-cubemaps-1"></a>

Cube mapping turns the six sides of a cube into a material's texture. To build the cube map, the scene gets projected and rendered six times from a single vantage point — one render per face. The surrounding scene is thereby captured either as six separate square textures or folded into six zones of one texture. Whatever sits around the object is what this texture records. Because reflections can stay blurry unless you're imitating a mirror, cube maps remain fairly small while still doing a good job of depicting reflections.

Beyond reflections, cube maps drive shadow color, ambient diffuse, and particle diffuse. They behave like bounce lighting, pulling colors from the surroundings and feeding them straight into the diffuse texture of materials within their specified radius.

For details on using environment probes and cubemaps, see [Environment Lighting](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/enviro-lighting-intro.md)

Cube maps rely on image-based lighting. For more, see [Image-Based Lighting](image-based-lighting.md).
