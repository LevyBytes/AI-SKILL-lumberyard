# Importing Splat Maps: Importing Splat Maps

<a id="source-importing-splat-maps"></a> <a id="source-importing-splat-maps-1"></a>

A splat map is an 8-bit monochrome bitmap `.bmp` file carrying weight data for every vertex across a terrain map. To make one, use a DCC tool — World Machine's Splat Converter, for instance.

In Lumberyard, every splat map operation runs through the **Terrain Texture Layers** editor.

**To import splat maps**

1. From Lumberyard Editor, pick **Tools**, **Other**, [**Terrain Texture Layers**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/terrain-texture-layers-intro.md).

1. Inside the **Terrain Texture Layers** editor, under **Layer Tasks**, tie each splat map to a texture layer: pick a layer, then choose **Assign Splat Map**.

1. At the prompt, pick a `.bmp` file. Assigning a splat map path to a layer is optional, but you can't assign more than one path to it.

1. Under **Layer Tasks**, choose **Import Splat Maps**. This wipes the terrain's current weight map and rebuilds it from the chosen splat maps.

1. From **Lumberyard Editor**, pick **Game**, **Terrain**, **Generate Terrain Texture**.

**Note**
Masking can't be applied to a splat map you've imported.
