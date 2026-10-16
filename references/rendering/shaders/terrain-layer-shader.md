# Terrain\.Layer Shader: Terrain\.Layer Shader, Terrain.Layer Shader, Shader Parameters, Shader Generation Parameters

<a id="source-terrainlayer-shader"></a> <a id="source-terrainlayer-shader-1"></a> <a id="source-shader-parameters-4"></a> <a id="source-shader-generation-parameters-3"></a>

The Terrain.Layer shader handles painting and blending terrain texture layers across a level. Alongside a bump map and a high-passed diffuse map, it also needs a height map with either offset bump mapping (OBM) or parallax occlusion mapping (POM) turned on. The height map drives how the materials blend; for instance, with pebbles on one material and dirt on another, you might want the pebbles to clearly stand apart from the dirt.

Keep these usage notes in mind for this shader:
+ The Detail normals texture isn't supplied externally — Lumberyard generates it in code.
+ Until you drop a texture into the **Decal** slot, the **Decal** parameters stay hidden under **Shader Params**. The **Decal Bumpmap** slot likewise shows up once you do this.
+ Put flow map textures in the **Detail** slot.

### Shader Parameters

**Blend Factor**
Adjusts how visible the blended layer is. Requires a height map. You must first enable the **OBM** or **OBM** shader generation parameter.
Default value: 0

**Blend Falloff**
Adjusts the blend falloff. Requires a height map. You must first enable the **OBM** or **OBM** shader generation parameter.
Default value: 1

**Detail bump scale**
You must first enable the **Detail mapping** shader generation parameter.
Default value:

**Detail gloss scale**
You must first enable the **Detail mapping** shader generation parameter.
Default value:

**DetailTextureStrength**
Sets how strong the diffuse map is, which governs how much detail texture shows through over the layer texture. Raise the value and only your Diffuse map remains visible.
Default value: 1

**Height bias**
You must first enable the **POM** shader generation parameter.
Default value: 0.5

**Indirect bounce color**
Sets how much color is bounced indirectly.
Default value: 136,136,136

****

Default value:

**OBM Displacement**
You must first enable the **OBM** shader generation parameter.
Default value: 0.01

**POM Displacement**
You must first enable the **POM** shader generation parameter.
Default value: 0.01

**Self shadow strength**
You must first enable the **POM** shader generation parameter.
Default value: 3

### Shader Generation Parameters

**Offset bump mapping (OBM)**
Applies offset bump mapping. Needs a height map (_displ format).

**Detail mapping**
Applies detail mapping.

**Parallax occlusion mapping (POM)**
Applies parallax occlusion mapping. Needs a height map (_displ format).
