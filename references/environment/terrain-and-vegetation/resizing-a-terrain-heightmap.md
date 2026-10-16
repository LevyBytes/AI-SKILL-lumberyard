# Resizing a Terrain Heightmap

<a id="source-resizing-a-terrain-heightmap-rotating-a-terrain-heightmap-creating-high-quality-terrain-importing-and-exporting-terrain-blocks-"></a> <a id="source-overview"></a> <a id="source-resizing-a-terrain-heightmap"></a> <a id="source-resizing-a-terrain-heightmap-1"></a>

Resizing the terrain heightmap means altering your heightmap's resolution. Terrain size comes from multiplying heightmap by meters per texel, and during a resize this product shouldn't go beyond 4096x4096 meters.

Meters per texel is the on-grid distance in meters between two neighboring vertices. So a value of two puts a grid point every two meters. Bigger values yield larger terrain, but at the same heightmap resolution it carries less detail.

**To resize a heightmap**

1. From Lumberyard Editor, click **Game**, **Terrain**, **Resize Terrain**.

1. For **Heightmap Resolution**, pick the value you want.

1. For **Meters Per Texel**, pick the value you want.
