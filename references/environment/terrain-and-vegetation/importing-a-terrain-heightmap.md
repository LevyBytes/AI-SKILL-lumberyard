# Importing a Terrain Heightmap: Importing a Terrain Heightmap

<a id="source-importing-a-terrain-heightmap"></a> <a id="source-importing-a-terrain-heightmap-1"></a>

To keep full 32-bit heightmap resolution, import your heightmap file in one of these formats.
+ `.asc`
+ `.bt` (binary terrain) – Highest precision
+ `.tif` (32-bit)

The formats below are supported but discouraged, since they import at 16-bit or 8-bit resolution. We suggest at least 16-bit for heightmaps, because 8-bit can leave terrain looking blocky.
+ `.pgm` (16-bit)
+ `.raw` (16-bit)
+ `.r16` (16-bit)
+ `.png` (8-bit)
+ `.bmp` (8-bit)
+ `.tif` (8-bit or 16-bit)

Lumberyard Editor only imports a single heightmap for the whole terrain. You can, though, import color or texture data into individual terrain tiles. For details on importing color maps, see [Importing a Megaterrain Texture](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-import-color-megaterrain.md).

When you try importing a file whose resolution differs from your current heightmap, Lumberyard asks you to pick one of these:
+ Clip the imported file to drop any values sitting outside your existing heightmap's boundary.
+ Resize the imported file, shrinking or stretching it to fit the heightmap. Resizing can introduce artifacts that leave terrain looking blocky.
+

**Note**
When your heightmap resolution exceeds your level's resolution, downsample the heightmap in an external graphics application before importing it into Lumberyard.
If, say, you try importing a 4k heightmap into a 2k level, Lumberyard offers to clip or resize it. That may do, but downsampling in an external graphics application gives better results.

**To import a heightmap**

1. From Lumberyard Editor, choose **Game**, **Terrain**, **Edit Terrain**.

1. In **Terrain Editor**, choose **File**, **Import Heightmap**.
