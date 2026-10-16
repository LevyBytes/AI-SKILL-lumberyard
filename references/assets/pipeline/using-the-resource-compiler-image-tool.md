# Using the Resource Compiler Image Tool: Using the Resource Compiler Image Tool

<a id="source-using-the-resource-compiler-image-tool"></a> <a id="source-using-the-resource-compiler-image-tool-1"></a>

Before the Resource Compiler image tool is available, you must install RC Shell Commands.

**Note**
The Texture Settings Editor is another way to manage texture settings for image files. For more information, see [Texture Settings Editor](../../rendering/materials-and-textures/texture-settings-editor/overview.md).

**To install RC Shell Commands**

1. Open [Lumberyard Setup Assistant](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-launcher-using.md).

1. On the **Install plugins** page, click **Install**.

With RC Shell Commands installed, the Resource Compiler image tool becomes usable.

**To open the Resource Compiler image tool**
+ From within a file explorer, right-click an image file and choose **RC Open Image**.

The Resource Compiler image tool lists the image processing presets defined in the `rc.ini` file, which sits in the `lumberyard_version\dev\Bin64vc141\rc` directory. Pick a preset to create the `imagefilename.exportsettings` file you can commit to your source control.

**To select an image processing preset and save it to an .exportsettings file**

1. Within the Resource Compiler image tool, under **Preset**, pick a preset from the drop-down menu.

1. (Optional) For more on the preset settings, click **Show preset info**.

1. Choose any other options you'd like to change, such as [MIP Control](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-generating-mipmaps.md).

1. Click **Generate Output**.

Both your `imagefilename.exportsettings` file and the resulting `imagefilename.dds` output land in the same directory as your source image.
