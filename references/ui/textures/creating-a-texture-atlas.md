# Creating a Texture Atlas: Creating a Texture Atlas, Texture Atlas File Format, Updating a Texture Atlas, Texture Atlas Output Files

<a id="source-creating-a-texture-atlas"></a> <a id="source-creating-a-texture-atlas-1"></a> <a id="source-texture-atlas-file-format"></a> <a id="source-updating-a-texture-atlas"></a> <a id="source-texture-atlas-output-files"></a>

Making a texture atlas means authoring a texture atlas (`.texatlas`) file. That file is plain text listing which image files belong in the atlas, and the Asset Processor builds any file carrying the `.texatlas` extension automatically.

### Texture Atlas File Format

Within the `.texatlas` file each line is a command run one after another in order. Blank lines get skipped.

**Comments**
A line beginning with `//` is treated as a comment.

**Example**

```
// This is a comment that is ignored.
```

**Properties**
A line containing an equals (`=`) sign counts as a property assignment. Any property you leave unset keeps its default.

The table below lists the properties you can configure.

| Property | Default Value | Purpose |
| --- | --- | --- |
| maxdimension | 4096 | The maximum width and height of the output texture atlas. |
| padding | 1 | The minimum number of extra pixels around each texture in the texture atlas. For compression purposes, the edge pixels of each texture are duplicated. The amount of duplication is determined by the calculation image_size + padding rounded up to the nearest compression unit of four. |
| poweroftwo | false | Whether the width and height of the output texture atlas is a power of two. If [PVRTC] compression is used for iOS, the output texture is a power of two regardless of this setting. |
| square | false | Whether the width and height of the output texture atlas is the same. If PVRTC compression is used for iOS, the output texture is a square regardless of this setting. |
| unusedcolor | #3CB371FF | The color for the unused space in the output texture atlas. |
| whitetexture | true | Whether to include a white texture with a path name of WhiteTexture in the output texture atlas. |
| presetname | TextureAtlas | The preset to use for image processing. If TextureAtlas is used as the `presetname`, either explicitly or by default, images will be compressed. This compression can lead to loss of image quality. |

Keep these points in mind as you assign property values:
+ Whitespace is permitted.
+ Property names and their values ignore case.
+ When the same property is assigned twice, only the final assignment counts.
+ Each of the following triggers an error to the Asset Processor and fails the asset processing job:
  + Unrecognized properties
  + Properties with incorrect values
  + Lines with more than one equal (=) symbol

**File Paths**
A line giving a path to an image file pulls that image into the atlas. Such paths may be relative to any watch folder the Asset Processor scans for assets. A line pointing at a file that won't load reports an error to the Asset Processor and fails the job. Any line that's neither a comment nor a property is taken to be an image file path.

**Example**

```
UI/Textures/LyShineExamples/button.tif
```

### Updating a Texture Atlas

Whenever a texture within the atlas changes, or an existing source `.texatlas` file changes, the Asset Processor rebuilds the atlas on its own.

### Texture Atlas Output Files

Two files come out of the Asset Processor to represent an atlas: a `.dds` file and a `.texatlasidx` file. The `.dds` holds a texture containing all the images named in the `.texatlas` file, while the `.texatlasidx` keeps coordinate and other image data.
