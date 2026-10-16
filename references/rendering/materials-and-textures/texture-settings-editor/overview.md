# Texture Settings Editor: Texture Settings Editor

<a id="source-texture-settings-editor"></a> <a id="source-texture-settings-editor-1"></a>

The Texture Settings Editor lets you tune the texture settings of one image at a time. That comes in handy when you tailor images per platform, for instance PC versus Android. You can dial in things like the compression scheme, mipmap generation parameters, and alpha map combinations for a given image. Editing an image's texture settings causes the Texture Settings Editor to write out a `.imagesettings` file that stores what you set.

These image formats are supported by the Texture Settings Editor:
+ `.bmp`
+ `.gif`
+ `.jpg`
+ `.jpeg`
+ `.png`
+ `.tga`
+ `.tif`
+ `.tiff`

**Note**
Running the Texture Settings Editor depends on the [Image Processing](../../../assets/image-processing.md) gem, which ships enabled by default.

An older Resource Compiler (RC) `.exportsettings` file can also be opened by the Texture Settings Editor. As soon as you change anything in it, the editor removes that file and writes a fresh `.imagesettings` file instead. When Perforce is turned on, it keeps track of the new or changed files for you.

The Texture Settings Editor's default settings live in the `ImageBuilderDefaultPresets.settings` file, and you are free to alter that defaults file however you need.

**To modify the default settings**

1. Copy the `ImageBuilderDefaultPresets.settings` file.

1. Navigate to the `lumberyard_version/dev/game_project/Config/ImageBuilder/` directory.

1. Paste the copied file and rename it to `ImageBuilderPresets.settings`.

1. In a text editor, make your changes and save.

**Note**
The earlier `rc.ini` file, which held the predefined presets used to generate your game's textures, is superseded by this file. For moving your settings across from `rc.ini`, see [Migrate RC.ini Settings to the Texture Settings Editor](migrate-rc-ini-settings-to-the-texture-settings-editor.md).

**Topics**
+ [Using the Texture Settings Editor](using-the-texture-settings-editor.md)
+ [Preview](using-the-texture-settings-editor.md)
+ [Texture Presets](texture-presets.md)
+ [Platform](texture-presets.md)
+ [Mipmap Settings](texture-presets.md)
+ [Migrate RC.ini Settings to the Texture Settings Editor](migrate-rc-ini-settings-to-the-texture-settings-editor.md)
