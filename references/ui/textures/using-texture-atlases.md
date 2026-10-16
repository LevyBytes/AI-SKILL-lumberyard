# Using Texture Atlases: Using Texture Atlases, Characteristics, Advantages

<a id="source-using-texture-atlases"></a> <a id="source-using-texture-atlases-1"></a> <a id="source-characteristics"></a> <a id="source-advantages"></a>

You can cut down draw calls by collecting individual textures into a texture atlas, then attaching one or more atlases to a UI canvas.

### Characteristics

UI canvases and texture atlases behave as follows:
+ Every UI canvas keeps its own list of texture atlases to load.
+ Atlases load alongside the UI canvas and unload when it does.
+ Should several UI canvases reference the same atlas, that atlas loads a single time.
+ When rendering textures, UI elements favor textures drawn from a loaded atlas whenever one is available.
+ An atlas stays loaded until every UI canvas that pulled it in has unloaded.

### Advantages

The chief benefits of texture atlases are:
+ A sizable drop in draw calls.
+ Better compression. Source textures whose dimensions aren't multiples of four go uncompressed, yet atlases are always compressed.
+ Guaranteed preloading of texture groups. Loading the canvas also loads its atlases.

For sample texture atlases, load the **UITextureAtlasSample** level in the Lumberyard SamplesProject.

**Topics**
+ [Characteristics](using-texture-atlases.md)
+ [Advantages](using-texture-atlases.md)
+ [Creating a Texture Atlas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-texture-atlases-creating.md)
+ [Adding Texture Atlases to a UI Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-texture-atlases-adding-texture-atlases-to-a-ui-canvas.md)
+ [Using Texture Atlases to Reduce UI Draw Calls](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-texture-atlases-using-texture-atlases-to-reduce-ui-draw-calls.md)
