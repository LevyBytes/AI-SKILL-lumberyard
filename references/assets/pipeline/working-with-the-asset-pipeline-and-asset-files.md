# Working with the Asset Pipeline and asset files: Working with the Asset Pipeline and asset files

<a id="source-working-with-the-asset-pipeline-and-asset-files"></a> <a id="source-working-with-the-asset-pipeline-and-asset-files-1"></a>

The Asset Pipeline takes source art and other assets and turns them into OS-specific, game-ready data. Getting your game ready to ship means building every game asset through the Asset Pipeline and packaging the results with your game for each operating system you support.

The Asset Processor (AP) is a background service that watches a configurable set of input directories for file changes. Whenever it spots a change, it consults configurable rules to work out what to do next. The aim is a set of game-ready versions of every asset, for each OS and each game directory, gathered in a spot called the asset cache. That cache stays apart from your input directory, and the Asset Processor can rebuild it entirely from your source assets.

**Note**
The asset cache should not be added to your source control.

The Asset Processor notices changes across the directories that hold input assets, treating the game directory as top priority. So assets you drop in the game directory take precedence over same-path assets in Lumberyard or in other lower-priority directories.

Each output directory inside the asset cache is a complete picture of every file (aside from executables and related files) the game needs to run. The Asset Processor tends that directory to keep it current, so fresh files become ready for the game and Lumberyard Editor with minimal delay. At runtime the game pulls assets only out of the asset cache, never straight from your input source folders.

**Topics**
+ [Using Asset Processor](using-asset-processor.md)
+ [Configuring the Asset Pipeline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-configuring.md)
+ [Configuring Image Processing](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-configuring-image-processing.md)
+ [Live Reloading and VFS](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-live-reloading.md)
+ [Compiling Shaders for Release Builds](../bundling/compiling-shaders-for-release-builds.md)
+ [Shader Compiler Proxy](../../rendering/shaders/shader-compiler-proxy.md)
+ [Shader Cache and Generation](../../rendering/shaders/shader-cache-and-generation/shader-cache.md)
+ [Game Startup Sequence](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-game-sequence.md)
+ [Asset Browser](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-browser-intro.md)
+ [Programming the Lumberyard AZCore Runtime Asset System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-asset-system-programming.md)
