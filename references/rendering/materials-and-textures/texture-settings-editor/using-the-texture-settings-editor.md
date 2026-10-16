# Texture Settings Editor: Using the Texture Settings Editor, Preview

<a id="source-using-the-texture-settings-editor"></a> <a id="source-preview"></a>

**To use the Texture Settings Editor**

1. From Lumberyard Editor, open **Tools**, **Asset Browser**.

1. Within the **Asset Browser**, browse to and pick a source file such as a `.tif` file.
Illustration: Select and preview the source file in the Asset Browser. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/texture-settings-editor.md)).

A preview of the texture is available along with its file size and dimensions, and the drop-down menu lets you preview the texture through these channels:
   + **RGB**
   + **Alpha**
   + **RGBA**

1. For additional detail, expand the arrow icon and choose the texture file shown under the source file.
Illustration: Select and preview the texture file in the Asset Browser. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/texture-settings-editor.md)).

These details about the texture are shown:
   + Compiled texture
   + File size
   + Resolution
   + Format
   + Mip count
   + Memory size
   + Color space
   + Image flag

1. Right-click the source file and pick **Edit Texture Settings** to launch the Texture Settings Editor.
Illustration: Open the source file in the Texture Settings Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/texture-settings-editor.md)).

1. Inside the Texture Settings Editor, the following are available to view:

1. **[Preview](using-the-texture-settings-editor.md)** – Preview of the processed image with the current settings.

1. **[Texture Presets](texture-presets.md)** – List of presets to choose.

1. **[Platform](texture-presets.md)** – Specify the different resolution adjustments on different platforms.

1. **[Mipmap Settings](texture-presets.md)** – Allows the adjustment of mipmap generation.

1. Once you are done, choose **Apply** to commit the current properties. Doing so writes out a settings file called `imageName.imagesettings` beside the source file.
**Note**
Should a legacy `.exportsettings` file already be tied to the texture file, that legacy file gets deleted for you automatically.
Choose the **?** icon to bring up the texture documentation.

### Preview

The preview panel supports the following:

Illustration: Open the texture file in the Texture Settings Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/texture-settings-editor.md)).

1. Use the drop-down menu to view the texture across these channels:
   + **RGB** – Shows all three color channels together (this is the default).
   + **R** – Renders just the red channel as grayscale.
   + **G** – Renders just the green channel as grayscale.
   + **Alpha** – Renders just the alpha channel as grayscale.
   + **RGBA** – Shows the alpha blended against the background.

1. **Preview tiled** – Shows the texture laid out in a 2x2 tiled arrangement. Otherwise the texture appears at a fixed size by default.

1. Hold down these shortcuts to alter the texture preview:
   + **Shift** – Switches the preview into **RGBA** mode.
   + **Alt** – Switches the preview into **Alpha** mode.
   + **Space** – Brings up a pop up window showing the texture at its true output size.

1. Use the arrow icons to step through the various mipmap previews. The original output image is Mip `0`.

1. Use the refresh icon to update the preview. The drop-down menu lets you choose between:
   + **Always refresh preview** – Updates on its own each time you change something.
   + **Press to refresh preview** – Leaves refreshing up to you, on demand.


Prerequisites: [owning command, object or section context](overview.md).
