# Configuring Image Processing: Configuring Image Processing

<a id="source-configuring-image-processing"></a> <a id="source-configuring-image-processing-1"></a>

Asset Processor handles images and textures on its own, readying them for Lumberyard game creation. Drop an image file anywhere inside your Lumberyard directory and Asset Processor notices it and converts it into a game-ready asset. Lumberyard ships several configuration files that govern the conversion, covering things like which colorspace to apply, the texture size, [whether to generate mip maps](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-generating-mipmaps.md), and more.

By [editing the configuration files](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-creating-image-processing-presets.md#asset-pipeline-creating-presets-imagecompiler-rc), you can build presets of your own. To put them to use, tack an existing or custom suffix onto your image file names. Reading those suffixes, Asset Processor selects the right preset and converts each image automatically.

Once Asset Processor finishes converting an image, the resulting `.dds` asset lands in the matching `lumberyard_version\dev\Cache` directory. The original source image stays where it was, unchanged.

To convert the image files, Asset Processor calls the Resource Compiler, `rc.exe` (found in `lumberyard_version\dev\Bin64vc141\rc`). The Resource Compiler also bundles an [image tool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-images-using-resourcecompiler-image-tool.md), which lets you hand-pick image presets, mip maps, and similar settings. That image tool can also emit an `imagefilename.exportsettings`, which you'll want to commit if your project uses source control such as Perforce. Committing the `.exportsettings` file keeps the texture rendering the same for everyone on the project.

Lumberyard supports these image file types:
+ TIFF – No grayscale
+ TGA – Indexed or true color only; no grayscale
+ PNG – RGB or RGBA only; no grayscale
+ BMP – Any format
+ GIF – Supported, but not an ideal texture format
+ JPG – Any format

The diagram below depicts the broad image-conversion workflow.

**Topics**
+ [Creating Image Processing Presets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-creating-image-processing-presets.md)
+ [Using Image Naming Conventions](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-using-image-naming-conventions.md)
+ [Using the Resource Compiler Image Tool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-images-using-resourcecompiler-image-tool.md)
+ [Generating Mip Maps](generating-mip-maps.md)
