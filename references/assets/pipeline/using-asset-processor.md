# Using Asset Processor: Using Asset Processor, Modifying the Asset Processor Configuration File, Using the Asset Processor Batch Program

<a id="source-using-asset-processor"></a> <a id="source-using-asset-processor-1"></a> <a id="source-modifying-the-asset-processor-configuration-file"></a> <a id="source-using-the-asset-processor-batch-program"></a>

Asset Processor is a background utility that watches for changes to your asset files. Once it spots a new or updated asset, it fires up the Resource Compiler (using `Rc.exe` for the FBX and ABC formats, and `AssetBuilder.exe` for everything else), processes the assets, and stows them in the cache. It then tells every running game or tool instance that the assets have been updated, so the game can reload them.

As part of Asset Processing, the Asset Processor builds and stores product and source dependencies. Here, a dependency describes how one product or source asset leans on another. Any given asset may carry zero or more of them, and these dependencies feed features like the [Asset Bundler](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-intro.md), which uses them to work out which assets have to come along when you bundle your game for release.

**Topics**
+ [Modifying the Asset Processor Configuration File](using-asset-processor.md)
+ [Using the Asset Processor Batch Program](using-asset-processor.md)
+ [Asset Processor Interface](asset-processor-interface/jobs.md)
+ [Enabling Asset Processor's Faster Scanning Mode](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-processor-faster-scanning.md)
+ [Importing Assets into Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-importing.md)
+ [Using Resource Compiler](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-rc.md)
+ [Debugging Asset Processor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-processor-debugging.md)

Thanks to Asset Processor, games can run on other platforms without their assets being deployed there. The assets are instead read from the asset cache on a connected Windows or macOS machine. Asset Processor also makes it possible to run games built on someone else's assets.

Asset Processor reaches an iOS or Android shader compiler server over a USB cable by proxying the requests through itself.

On Windows, Asset Processor launches on its own if you start Lumberyard Editor with automatically maintained connections. It also relaunches automatically whenever you change one of the data files it depends on or pull a new version.

On macOS, you have to start Asset Processor by hand from a command line window. It lives in the `lumberyard_version/dev/BinMac64` directory.

**Note**
Symbolic links aren't supported with Asset Processor on macOS. To keep Asset Processor running smoothly on macOS, follow these guidelines:
Don't point your cache directory at a symbolic link when keeping compiled assets in one central spot.
Don't keep your source project assets inside a symbolic link directory.
Use a dedicated cache directory. Don't share that cache with a Windows machine that's also running Asset Processor.

The Asset Processor options are reachable from the notification area on the taskbar.

You don't need to shut Asset Processor down when pulling the latest from source control, and you can launch Lumberyard Editor even while it's still chewing through your assets.

That said, when you're not using the game or Lumberyard Editor, you can quit Asset Processor by right-clicking its icon in the Windows taskbar notification area or the macOS menu bar.

Asset Processor can also stream files straight to running console games, sparing the game device from holding the assets locally. This is the virtual file system (VFS), and it's a prerequisite for live reloading on those platforms. For more information, see [Live Reloading and VFS](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-live-reloading.md).

### Modifying the Asset Processor Configuration File

Use the `AssetProcessorPlatformConfig.ini` configuration file (located in the `lumberyard_version/dev/` directory) to perform the following tasks:
+ Register new file types for Asset Processor to hand off to the Resource Compiler or copy into the cache, or revise existing file-type rules.
+ Update the ignore list.
+ Declare which platforms are currently switched on. The default is whatever host platform Asset Processor runs on, and it builds assets for that host automatically. For instance, running on Windows it builds Windows assets even when **pc** isn't enabled in the `.ini` file; running on macOS it builds macOS assets even when **osx_gl** isn't enabled. To build for other platforms, edit the `.ini` file and name the ones you want.
+ Point Asset Processor at extra folders to watch. You might, for example, list folders like shared particle libraries and the textures that go with them across projects.
+ Name which files cause related files to rebuild. This is called metafile fingerprinting.

For game-specific overrides, drop an `AssetProcessorGamePlatformConfig.ini` file into your game assets directory. It's read after the root configuration file and can layer on extra game-specific settings for the ignore list, platforms, and file types.

For more information about these configuration files, see [Configuring the Asset Pipeline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-configuring.md).

### Using the Asset Processor Batch Program

The `AssetProcessorBatch.exe` application compiles every asset for the current project and the enabled platforms. When it finishes without errors, it exits with a `0` code. The Asset Processor Batch program slots nicely into your build system for automation.

The `AssetProcessorBatch.exe` file accepts the following command line parameters for overriding the default behavior:
+ `/platforms=comma separated list`
+ `/gamefolder=name of game folder`

Example:

`AssetProcessorBatch.exe /platforms=pc,ios /gamefolder=SamplesProject`
