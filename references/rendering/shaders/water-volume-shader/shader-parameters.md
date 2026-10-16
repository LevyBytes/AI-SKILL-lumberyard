# WaterVolume Shader: WaterVolume Shader, Shader Parameters

<a id="source-watervolume-shader"></a> <a id="source-watervolume-shader-1"></a> <a id="source-shader-parameters-1"></a>

The Watervolume shader renders volumetric bodies of water — lakes, pools, rivers — and supplies assorted reflection, ripple, and foam effects. For the ocean, switch to the [Water Shader](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/shader-ref-water.md) instead. Keep these usage notes in mind for this shader:
+ The Detail normals texture isn't supplied externally — Lumberyard generates it in code.
+ Until you drop a texture into the **Decal** slot, the **Decal** parameters stay hidden under **Shader Params**. The **Decal Bumpmap** slot likewise shows up once you do this.
+ Put flow map textures in the **Detail** slot.

### Shader Parameters

**Detail normals scale**
Scales how intense the detail bump normals are.
Default value: 0.5

**Detail tiling**
Controls the detail bump tiling.
Default value: 2.5

**Env projection scale**
Controls the projection scale — that is, the tiling — of the chosen environment map.
Default value: 20

**Env reflection amount**
Controls the environment map's reflection amount, which Specular Color can offset.
Default value: 1

**Flow map scale**
Controls the flow map texture's scale, meaning its tiling. Enable **Water flow map** under **Shader Generations Params** to access this property.
Default value: 0

**Flow speed**
Sets how fast the flow effect moves. You must first enable the **Water flow** shader generation parameter.
Default value: 0

**Foam amount**
Controls how much foam sits on the water surface. You must first enable the **Foam** shader generation parameter.
Default value: 1

**Foam soft intersection**
Controls how foam reacts to contact areas. Foam gathers around intersecting objects and the terrain once it nears the surface. You must first enable the **Foam** shader generation parameter.
Default value: 0.75

**Foam tiling**
Sets how much the foam texture tiles. You must first enable the **Foam** shader generation parameter.
Default value: 12

**Normals scale**
Controls the normals scale. Don't mix this parameter up with Detail normals.
Default value: 1.25

**Rain ripples tiling**
Sets how much the rain ripples texture tiles.
Default value: 1

**Realtime reflection amount**
Governs how much the Realtime Reflection reflects.
Default value: 1

**Soft intersection factor**
Behaves like Foam soft intersection but applies to the base water surface.
Default value: 1

**Tiling**
Adjusts how much the texture map tiles over the water surface.
Default value: 10

**Vertex wave scale**
Sets the strength of the vertex-displaced wave animation.
Default value: 0.125
