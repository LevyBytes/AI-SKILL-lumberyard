# Texture Settings Editor: Texture Presets, Platform, Mipmap Settings

<a id="source-texture-presets"></a> <a id="source-platform"></a> <a id="source-mipmap-settings"></a>

Within **Texture presets**, the following are available:

Illustration: Set the texture presets for the file in the Texture Settings Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/texture-settings-editor.md)).
+ **Active preset** – Open the drop-down menu to see which presets you can apply to a texture. The preview panel updates right away with the texture using the chosen preset's values, and the texture properties update too.
**Note**
A variety of presets is supported by the Texture Settings Editor, each defining the options applied when an image asset compiles. On opening, the editor reads the main settings and presets from this file under the game project folder:
`lumberyard_version\dev\game_project\Config\ImageBuilder\ImageBuilderPresets.settings`
When that file is absent, the editor falls back to the default settings in this file:
`lumberyard_version\dev\Gems\ImageProcessing\Code\Source\ImageBuilderDefaultPresets.settings`
+ Use the reset icon to return every texture property to the current preset's default values.
+ Use the info icon to pop up a window showing the current settings.
Illustration: View the preset info for the texture in the Texture Settings Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/texture-settings-editor.md)).
+ **Active file conventions** – Naming convention that the current preset setting supports. For more, see [Texture Map Types](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mat-texture-types.md).
+ **Suppress spec reduction** – Normally, when Lumberyard Editor drops from high to low specification, textures shrink automatically so they fit into graphics card memory. Enabling this setting overrides every resolution-reduction setting, keeping the texture at its original size across all quality levels. Turning it on is advised for textures that contain text.

For more, see [Editor Settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-menus.md#lumberyard-editor-menus-config-spec).

### Platform

Under **Platform**, the following can be set.

Illustration: Set the platform settings in the Texture Settings Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/texture-settings-editor.md)).

****

| Setting | Description |
| --- | --- |
| **Platform** | Lumberyard supports the following platforms: PC, Android, iOS and macOS. |
| **DownRes** | Specify the resolution for each platform.  You can specify the following values: **0** keeps full resolution; **1** halves the resolution and cuts memory use to ¼; **2** cuts the resolution to 1/4 and memory to 1/16; **3** to 1/8 and 1/64; **4** to 1/16 and 1/256; **5** to 1/32 and 1/1024. |
| **Size** | Compiled texture resolution calculated according to the **DownRes** value. |
| Format | Compiled texture format on the platform. |

### Mipmap Settings

Under **Mipmap Settings**, the following can be set.

Illustration: Set the Mipmap Settings in the Texture Settings Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/texture-settings-editor.md)).

****

| Mipmap Settings | Description |
| --- | --- |
| **Enable** | Enable or disables mipmap generation for the current texture. |
| **Maintain Alpha Coverage** | Specifies if the manual adjustment of alpha channel mipmaps is allowed or not. |
| **Alpha Test Bias** | Mipmap's alpha will be multiplied with a scale based on alpha coverage.This value will be applied to the final results as an offset.You can only set this setting if Maintain Alpha Coverage is set. Valid values: `0` to `100` |
| **Pixel Sampling Type** | Specifies how the pixel is generated when sampling mipmaps. You can specify the following options: **Max**, **Min** or **Sum**. |
| **Filter Method** | Specifies the filter method used to process the mipmap. You can specify the following options: **Point**, **Average**, **Linear**, **Bilinear**, **Gaussian**, **BlackmanHaris** or **KaiserSinc**. |


Prerequisites: [owning command, object or section context](overview.md).
