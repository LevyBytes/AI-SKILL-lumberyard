# Build And Bundle Assets For Release In Lumberyard, Working With The Asset Pipeline And Asset Files, Using Asset Processor

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Build and bundle assets for release in Lumberyard; Working with the Asset Pipeline and asset files; Using Asset Processor.

## Build and bundle assets for release in Lumberyard

### Build and bundle assets for release in Lumberyard

Drawing on the [Starter Game sample project](sample-level-starter-game.md), this walkthrough takes you through compiling the code and assets needed to ship a Lumberyard title. By the finish you'll know how to:
+ Produce a release build of your game's executable.
+ Lay out the directory structure a release build wants.
+ Compile shaders and generate shader paks.
+ Compile auxiliary data, such as configuration information and gem assets.
+ Assemble bundled content using the asset bundling system.
+ Run a stand-alone release build for your project.

### Prerequisites

You'll want each of the following in place before running the procedures here:
+ Amazon Lumberyard. [Download the latest version of Amazon Lumberyard].
+ Visual Studio 2017 or Visual Studio 2019 installed and set up for C++ development. The commands shown here build with Visual Studio 2019. On Visual Studio 2017, swap every `vc142` for `vc141` and every `vs2019` for `vs2017`. [Download Visual Studio from Microsoft].
+ (Recommended) A bit of background on [Asset Bundler concepts and terminology](asset-bundler-concepts.md). Seed lists and asset lists drive the bundles built here.

### Configure Lumberyard to build the Starter Game project

1. Launch the Amazon Lumberyard Project Configurator.

1. Pick **Starter Game**, then over at the Project Configurator screen's top-right click **Set as default**.

1. Open a command prompt and move to the Lumberyard root directory at `lumberyard_dir\dev`.

1. Set up Starter Game's build system and generate the configuration files:

```
   lmbr_waf configure
   ```

### Create a release build

1. Open a command prompt and move to the Lumberyard install root directory.

1. Make a profile build with the **all** build spec. How long this takes hinges on your hardware.

```
   lmbr_waf build_win_x64_vs2019_profile -p all
   ```

Running this guarantees your editor, asset processor, asset builders, and the rest of your edit-time content are current. It's also a prerequisite for shader generation.

1. Produce a release build with the **game_and_engine** build spec. This too depends on your hardware, though it should finish quicker than a full profile build.

```
   lmbr_waf build_win_x64_vs2019_release -p game_and_engine
   ```

### Create a directory structure for the game release

1. Open a command prompt and move to the Lumberyard install root directory.

1. Make a directory to hold your game release. The command below creates the release directory `C:\Users\username\StarterGameRelease`:

```
   mkdir %USERPROFILE%\StarterGameRelease
   ```
**Note**
You're free to put this directory wherever you like, but the remaining steps assume it's at the path shown. Stashing it anywhere inside your Lumberyard install isn't advised — that makes spotting missing assets and diagnosing bundle problems harder.

1. Make a subdirectory to hold the game binaries and libraries:

```
   mkdir %USERPROFILE%\StarterGameRelease\release
   ```

1. Copy what's in the release build into the `StarterGameRelease\release` directory:

```
   xcopy /s Bin64vc142.Release %USERPROFILE%\StarterGameRelease\release
   ```

Should the prompt **Does *path* specify a file name or directory name on the target?** appear, pick **Directory**.
**Note**
A release build packs in some metadata, like debug symbols held in a `.pdb` file. As you ready your game to ship, strip out any compiler metadata that comes across but isn't needed to launch or run the title.

1. Make a subdirectory to hold the game data:

```
   mkdir %USERPROFILE%\StarterGameRelease\startergame
   ```

The rest of the steps here walk through building your game data and copying it into this directory.

### Export level data

1. Open the Lumberyard Editor and bring up the Starter Game level by choosing **File** > **Open Level** (Ctrl+O) and picking the **SinglePlayer** level.

1. From the Editor's main menu, choose **Game** > **Play Game** (Ctrl+G) to drop into Game mode. Roam the level so its shader assets load. Take in as much of it as you can so none get left behind.

You can also coax shaders to load by flying the camera around the editor's viewport, but be sure you cover the area near the player's starting point. Miss it and the standalone game executable comes up black.

1. From the Editor's main menu, choose **Game** > **Export to Engine** (Ctrl+E) to export the level data into a `.pak`.

### Generate shaders and auxiliary data

1. Open a command prompt and move to `lumberyard_dir\dev\Tools\CrySCompileServer\x64\profile`.

1. Kick off the shader compiler. **Don't close the command prompt.**

```
   CrySCompileServer.exe
   ```

1. Open a second command prompt and move to the Lumberyard install root directory.

1. Compile and package the shaders:

```
   lmbr_pak_shaders.bat StarterGame D3D11 pc
   ```

Once the shaders are built, close the command prompt window running `CrySCompileServer.exe`.

1. Copy the compiler-generated shader `.pak` files into the game data folder:

```
   copy build\pc\StarterGame\* %USERPROFILE%\StarterGameRelease\startergame
   ```

1. Produce the game's auxiliary data:

```
   Tools\Python\python3 BuildReleaseAuxiliaryContent.py --platforms pc --buildFolder Bin64vc142
   ```

That auxiliary data takes in the configuration the engine and game lean on for loading, plus the level data.

1. Copy the auxiliary data over to the release directory:

```
   xcopy /s startergame_pc_paks %USERPROFILE%\StarterGameRelease
   ```

### Generate game asset bundles

1. Open a command prompt and move to the Lumberyard install root directory.

1. Bundle the assets the game engine needs:

```
   Bin64vc142\AssetBundlerBatch.exe assetLists --addDefaultSeedListFiles --assetListFile engine.assetlist
   Bin64vc142\AssetBundlerBatch.exe bundles --assetListFile engine_pc.assetlist --outputBundlePath %USERPROFILE%\StarterGameRelease\startergame\engine.pak
   ```

That turns out the `engine_pc.pak` file in your release folder. Whatever the engine and gems depend on lives in the engine pak.

1. Bundle game content and level assets:

```
   Bin64vc142\AssetBundlerBatch.exe assetLists ^
        --addSeed Levels\Game\SinglePlayer\level.pak ^
        --addSeed project.json ^
        --addSeed gems.json ^
        --addSeed scripts/ai/navigation.xml ^
        --assetListFile startergame.assetlist
   Bin64vc142\AssetBundlerBatch.exe bundles --assetListFile startergame_pc.assetlist --outputBundlePath %USERPROFILE%\StarterGameRelease\startergame\startergame.pak
   ```

That turns out the `startergame_pc.pak` file in your release folder.
**Important**
`--addSeed` wants a path measured from your project folder (for source assets) or from the asset cache (for product assets). With Starter Game, the project's source assets sit in `lumberyard_dir\dev\StarterGame`. When adding a seed, steer clear of absolute paths and of paths measured from the current directory.

### Run your packaged release

1. Open a command prompt and move to your packaged release at `%USERPROFILE%\StarterGameRelease`.

1. Run your game's launcher executable and bring up the map:

```
   release\StarterGameLauncher.exe +map singleplayer
   ```

Provided your content bundles are right, the starter game loads and is playable. Hit **Alt+F4** to quit the game.

Seeing objects render but textures missing usually signals that you forgot to export the level before packaging the assets, or that you left the `level.pak` file out of the seeds. Some shaders could also be absent — travel the level again and rebuild the shader package.

When the test fails, a handful of familiar problems can show up. You might see error messages, watch the launcher shut down, or land on a black screen. For deeper troubleshooting help, see [Resolving Missing Assets](asset-bundler-assets-resolving.md) and [Compiling Shaders for Release Builds](asset-pipeline-shader-compilation.md).

**Note**
Running the release build spins up a `User` subdirectory beneath your release build directory. Be sure to delete that directory before you ship the release build.

### Next Steps

With the basics of bundling assets for release behind you, here's where to read next:
+ Find out how bundles get mounted so you can stream content in dynamically. See [Creating Multiple Asset Bundles](asset-bundler-tutorial-multiple-bundles.md).
+ Explore what the asset bundler can do. See [Lumberyard Asset Bundler Command-Line Tool Reference](asset-bundler-command-line-reference.md).
+ Learn how to scan for missing dependencies inside your bundles. See [Using the Missing Dependency Scanner](asset-bundler-missing-dependency-scanner.md)
+ For Asset Bundler questions and support, see [the Amazon Lumberyard forums].

## Working with the Asset Pipeline and asset files

### Working with the Asset Pipeline and asset files

The Asset Pipeline takes source art and other assets and turns them into OS-specific, game-ready data. Getting your game ready to ship means building every game asset through the Asset Pipeline and packaging the results with your game for each operating system you support.

The Asset Processor (AP) is a background service that watches a configurable set of input directories for file changes. Whenever it spots a change, it consults configurable rules to work out what to do next. The aim is a set of game-ready versions of every asset, for each OS and each game directory, gathered in a spot called the asset cache. That cache stays apart from your input directory, and the Asset Processor can rebuild it entirely from your source assets.

**Note**
The asset cache should not be added to your source control.

The Asset Processor notices changes across the directories that hold input assets, treating the game directory as top priority. So assets you drop in the game directory take precedence over same-path assets in Lumberyard or in other lower-priority directories.

Each output directory inside the asset cache is a complete picture of every file (aside from executables and related files) the game needs to run. The Asset Processor tends that directory to keep it current, so fresh files become ready for the game and Lumberyard Editor with minimal delay. At runtime the game pulls assets only out of the asset cache, never straight from your input source folders.

**Topics**
+ [Using Asset Processor](asset-pipeline-processor.md)
+ [Configuring the Asset Pipeline](asset-pipeline-configuring.md)
+ [Configuring Image Processing](asset-pipeline-configuring-image-processing.md)
+ [Live Reloading and VFS](asset-pipeline-live-reloading.md)
+ [Compiling Shaders for Release Builds](asset-pipeline-shader-compilation.md)
+ [Shader Compiler Proxy](asset-pipeline-shader-compiler.md)
+ [Shader Cache and Generation](mat-shaders-custom-dev-cache-intro.md)
+ [Game Startup Sequence](asset-pipeline-game-sequence.md)
+ [Asset Browser](asset-browser-intro.md)
+ [Programming the Lumberyard AZCore Runtime Asset System](asset-pipeline-asset-system-programming.md)

## Using Asset Processor

### Using Asset Processor

Asset Processor is a background utility that watches for changes to your asset files. Once it spots a new or updated asset, it fires up the Resource Compiler (using `Rc.exe` for the FBX and ABC formats, and `AssetBuilder.exe` for everything else), processes the assets, and stows them in the cache. It then tells every running game or tool instance that the assets have been updated, so the game can reload them.

As part of Asset Processing, the Asset Processor builds and stores product and source dependencies. Here, a dependency describes how one product or source asset leans on another. Any given asset may carry zero or more of them, and these dependencies feed features like the [Asset Bundler](asset-bundler-intro.md), which uses them to work out which assets have to come along when you bundle your game for release.

**Topics**
+ [Modifying the Asset Processor Configuration File](#asset-pipeline-processor-config)
+ [Using the Asset Processor Batch Program](#asset-pipeline-processor-batch-processing)
+ [Asset Processor Interface](asset-pipeline-processor-ui.md)
+ [Enabling Asset Processor's Faster Scanning Mode](asset-processor-faster-scanning.md)
+ [Importing Assets into Lumberyard](asset-pipeline-importing.md)
+ [Using Resource Compiler](asset-pipeline-rc.md)
+ [Debugging Asset Processor](asset-processor-debugging.md)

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

Asset Processor can also stream files straight to running console games, sparing the game device from holding the assets locally. This is the virtual file system (VFS), and it's a prerequisite for live reloading on those platforms. For more information, see [Live Reloading and VFS](asset-pipeline-live-reloading.md).

### Modifying the Asset Processor Configuration File

Use the `AssetProcessorPlatformConfig.ini` configuration file (located in the `lumberyard_version/dev/` directory) to perform the following tasks:
+ Register new file types for Asset Processor to hand off to the Resource Compiler or copy into the cache, or revise existing file-type rules.
+ Update the ignore list.
+ Declare which platforms are currently switched on. The default is whatever host platform Asset Processor runs on, and it builds assets for that host automatically. For instance, running on Windows it builds Windows assets even when **pc** isn't enabled in the `.ini` file; running on macOS it builds macOS assets even when **osx_gl** isn't enabled. To build for other platforms, edit the `.ini` file and name the ones you want.
+ Point Asset Processor at extra folders to watch. You might, for example, list folders like shared particle libraries and the textures that go with them across projects.
+ Name which files cause related files to rebuild. This is called metafile fingerprinting.

For game-specific overrides, drop an `AssetProcessorGamePlatformConfig.ini` file into your game assets directory. It's read after the root configuration file and can layer on extra game-specific settings for the ignore list, platforms, and file types.

For more information about these configuration files, see [Configuring the Asset Pipeline](asset-pipeline-configuring.md).

### Using the Asset Processor Batch Program

The `AssetProcessorBatch.exe` application compiles every asset for the current project and the enabled platforms. When it finishes without errors, it exits with a `0` code. The Asset Processor Batch program slots nicely into your build system for automation.

The `AssetProcessorBatch.exe` file accepts the following command line parameters for overriding the default behavior:
+ `/platforms=comma separated list`
+ `/gamefolder=name of game folder`

Example:

`AssetProcessorBatch.exe /platforms=pc,ios /gamefolder=SamplesProject`
