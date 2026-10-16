# Finding the Texture Name: Finding the Texture Name

<a id="source-finding-the-texture-name"></a> <a id="source-finding-the-texture-name-1"></a>

****

| --- |
| The tools and features referenced on this page are legacy. To keep using legacy tools in Lumberyard Editor, turn off the CryEntity Removal gem by way of the Project Configurator or the command line. For background on legacy features, consult the Lumberyard Legacy Reference. |

Nodes in the **Script Canvas** editor can reference textures by name. That name is usually the path that starts at the top asset directory.

**To find the texture name**

1. From Lumberyard Editor, open **Tools**, **Asset Browser**.

1. Within the **Asset Browser**, browse to the texture file.

1. Right-click that texture file and pick **Copy Path to Clipboard**, which puts the file's path on the clipboard.

1. Trim away the leading portions of the path to arrive at the texture name.

**Examples**

| Asset Location | Copied Path | Path to Delete | Texture Name to Reference |
| --- | --- | --- | --- |
| Project | lumberyard_version\dev\SamplesProject\textures\defaults\white.tif | lumberyard_version\dev\SamplesProject\ | textures\defaults\white.tif |
| Gem | lumberyard_version\dev\Gems\Rain\Assets\Textures\Rain\rainfall.tif | lumberyard_version\dev\Gems\Rain\Assets\ | Textures\Rain\rainfall.tif |
| Editor | lumberyard_version\dev\Editor\Plugins\ParticleEditorPlugin\defaults\feather01.tif | lumberyard_version\dev\ | Editor\Plugins\ParticleEditorPlugin\defaults\feather01.tif |
| Engine | lumberyard_version\dev\Engine\textures\skys\night\half_moon.tif | lumberyard_version\dev\Engine\ | textures\skys\night\half_moon.tif |
