# Changing Terrain Tile Resolution: Changing Terrain Tile Resolution

<a id="source-changing-terrain-tile-resolution"></a> <a id="source-changing-terrain-tile-resolution-1"></a>

A terrain layer can be split into several tiles, and each tile can be painted at a resolution anywhere from 64x64 to 2048x2048 kilometers. Higher resolutions make the transitions between terrain texture layers softer.

When you know players will linger in particular parts of a level — and thus get a longer look at the terrain — you can conserve resources by raising the resolution only in those spots. The process has two steps:

First you subdivide the texture layer, and then you change individual tile resolutions, as shown below:

**To subdivide the terrain texture layer**

1. From Lumberyard Editor, pick **Tools**, **Other**, **Terrain Texture Layers**.

1. Choose **File**, **Refine Terrain Texture Tiles**. The layer now splits into 2x2 (4) tiles.

1. Do step 2 again. The layer now breaks into 4x4 (16) tiles.

1. Only repeat as far as you need, since there's no way to undo this and cut the tile count back.

**To change terrain tile resolution**

1. From Lumberyard Editor, pick **Game**, **Terrain**, **Export/Import Megaterrain Texture**.

1. In **Terrain Texture**, choose the tile whose resolution you want to change. Then choose **Change tile resolution**.

1. Pick a new resolution and then choose **OK**. Choose **Close**.
