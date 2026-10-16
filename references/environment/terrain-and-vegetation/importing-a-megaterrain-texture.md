# Importing a Megaterrain Texture: Importing a Megaterrain Texture

<a id="source-importing-a-megaterrain-texture"></a> <a id="source-importing-a-megaterrain-texture-1"></a>

A megaterrain texture — also called a color map — spans some or all of the terrain. Visible from far off, it gives you broad, sweeping views. The closer the camera gets to the ground, the more this texture yields to the finer terrain textures.

You can bring in data tile by tile, but the more typical approach is one single megaterrain texture covering the whole terrain.

**Note**
Tile edges are not matched or corrected by Lumberyard. Author your tile data so that the edges of neighboring tiles line up, or your level may show visible seams. For megatexture terrains, only the BMP image format is supported.

**To import a megaterrain texture**

1. From Lumberyard Editor, pick **Tools**, **Terrain Editor**.

1. Inside the **Terrain Editor**, pick **Tools**, **Export/Import Megaterrain Texture**.

1. Click and drag to mark the tiles you're after.

1. Choose **Import**, pick your megaterrain texture file, and then choose **Open**.
