# Using Image Naming Conventions: Using Image Naming Conventions

<a id="source-using-image-naming-conventions"></a> <a id="source-using-image-naming-conventions-1"></a>

Any [image processing preset](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-creating-image-processing-presets.md), stock or homemade, is fair game. Just tack its suffix onto the end of the file name before you drop the file into your Lumberyard directory.

**Example**
Building an image you mean to use as a decal? Append the `_decal` suffix to the file name ahead of the extension. To turn `scorchmark.tif` into a decal, for instance, rename it `scorchmark_decal.tif`. Drop it into your Lumberyard directory afterward and Asset Processor handles it automatically.

Plenty of presets already ship with the engine. For the full roster, check the `rc.ini` file in the `lumberyard_version\dev\Bin64vc141\rc` directory.

A handful of the existing presets are:
+ `_diff` – Albedo
+ `_spec`, `_refl` – Specular textures
+ `_ddn` – Normal map texture
+ `_ddna` – Normal map texture with smoothness in alpha
+ `_bump` – Converts grayscale texture to normal map
+ `_displ` – Displacement map
+ `_decal` – Decal
+ `_detail` – Merged detail maps
+ `_cm`, `_cubemap` – HDR reflection textures
+ `_cch` – Color chart
+ `_mask` – Grayscale mask
+ `_sss`, `_trans`, `_opac` – Opacity
