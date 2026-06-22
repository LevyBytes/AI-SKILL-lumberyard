# Verifying That Bundles Contain Required Assets, Using Bundle Mode To Test Bundles, Bundle Game Assets In Amazon Lumberyard, Creating Image Processing Presets ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Verifying that Bundles Contain Required Assets; Using Bundle Mode to Test Bundles; Bundle game assets in Amazon Lumberyard; Creating Image Processing Presets; Asset IDs and File Paths.

## Verifying that Bundles Contain Required Assets

### Verifying that Bundles Contain Required Assets

After your team turns out a release build with bundled game assets, you'll want confirmation that the bundles carry everything needed to ship the game. Throughout the development process, reach for the tools of the Lumberyard asset bundling system to confirm that your asset bundles hold the assets they require.

A good habit is to confirm your bundles hold their required assets across every phase of development:

1. When you start

1. While you develop

1. In development builds

1. In release builds

### When You Start

As your game starts taking shape, make sure you set up the references to whatever assets your product needs at runtime. To learn how to emit product dependencies for your custom asset types, see the [Declare Product Dependencies](asset-builder-custom.md#asset-builder-custom-create-builder-class-optional-declare-product-dependencies) section on the [Creating a Custom Asset Builder](asset-builder-custom.md) page.

### While You Develop Your Game

Bundling assets later in development can throw errors. Bundling sooner is one way to sidestep them. Even so, before you've nailed down a seed list or built any bundles, there are moves you can make to head off nasty surprises down the line.

### Before You Build a Seed List

Ahead of building a seed list, the missing dependency scanner can hunt for asset references that might be short a dependency. See [Using the Missing Dependency Scanner](asset-bundler-missing-dependency-scanner.md) for more.

### After You Have a Seed List

Once a seed list is built but before you bundle the assets, the Asset Validation Gem lets you confirm that asset loads trace back to seeds. See [Using the Asset Validation Gem to Verify Seeds](asset-bundler-asset-validation-gem.md) for more.

### In Development Builds

With bundles generated for your game, run it in bundle mode against a development build of the editor or launcher. While bundle mode is on, the `sys_report_files_not_found_in_paks` console variable surfaces any asset files absent from your game `.pak` files. See [Using Bundle Mode to Test Bundles](asset-bundler-bundle-mode.md) for more.

### In Release Builds

Just as with development builds, bundle mode together with the `sys_report_files_not_found_in_paks` console variable will turn up missing asset files in release builds. See [Using Bundle Mode to Test Bundles](asset-bundler-bundle-mode.md) for more.

**Topics**
+ [When You Start](#asset-bundler-assets-verifying-as-you-start)
+ [While You Develop Your Game](#asset-bundler-assets-verifying-as-you-develop-your-game)
+ [In Development Builds](#asset-bundler-assets-verifying-in-development-builds)
+ [In Release Builds](#asset-bundler-assets-verifying-in-release-builds)
+ [Using the Missing Dependency Scanner](asset-bundler-missing-dependency-scanner.md)
+ [Using the Asset Validation Gem to Verify Seeds](asset-bundler-asset-validation-gem.md)
+ [Using Bundle Mode to Test Bundles](asset-bundler-bundle-mode.md)

## Using Bundle Mode to Test Bundles

### Using Bundle Mode to Test Bundles

Bundle mode is a workflow that has asset loading favor bundles ahead of loose cache assets. After the seed lists for packaging your game are built, bundle mode plus the `sys_report_files_not_found_in_paks` console variable let you put your packaging rules to the test. With bundle mode you can load and report on problems across all the bundles (the game `.pak` files) from a location you name, no release build required.

Working with bundle mode breaks into two main jobs:
+ Switching on missing-asset reporting for assets that aren't in bundles. This is what flips on "bundle mode".
+ Mounting and loading your game's bundles.

Once reporting is on, the `sys_report_files_not_found_in_paks` console variable speaks up whenever an asset loads that lives in none of your bundles. By loading bundles selectively and running `sys_report_files_not_found_in_paks`, you can pin down which assets still need to go into your bundles.

### Enabling Bundle Mode

Turn bundle mode on by giving the `sys_report_files_not_found_in_paks` console variable a value of `1`,`2`, or `3`. With a value of `1`, missing files are written as log entries and no warning messages are raised.

The list that follows shows the valid arguments for the `sys_report_files_not_found_in_paks` console variable.

```
0 = Disabled
1 = Log
2 = Warning
3 = Error
<Every other value> = Error
```

### Log File Entries

Each missing file is logged with an entry along these lines:

```
Missing from bundle: @assets@\levels\milestone2\auto_resourcelist.txt
```

Run the `sys_report_files_not_found_in_paks` console variable with the launcher and the error messages land in a log file under your cache user directory. On a PC, that's at `lumberyard_version\dev\Cache\project_name\pc\user\log\logs\pakmissingassets.log`.

### Setting the Console Variable

Switching the console variable on ahead of starting the editor or launcher guarantees that every missing asset gets reported. To keep the console variable on whenever you run the editor or launcher, edit these files:

Editor: `lumberyard_version\dev\editor.cfg`

Runtime: `lumberyard_version\dev\project_name\autoexec.cfg`

You can also flip the console variable on at runtime through the console (**~**) or the remote console. For the remote console, see [Universal Remote Console](lumberyard-remote-console.md).

### Bundle Mode Commands

Two commands come with bundle mode:
+ **loadbundles** *<bundle_directory>* *<extension>* – Pulls every bundle from the directory you name into the game. Pass no arguments and the directory falls back to `Bundles` with the extension `.pak`.

Say you run the Starter Game project and type `loadbundles` bare: Lumberyard then loads every source file carrying the `.pak` extension out of the `lumberyard_version\dev\StarterGame\Bundles` directory.
+ **unloadbundles** – Drops any bundle that `loadbundles` brought in.

### Using Bundle Mode Example

The walkthrough below shows bundle mode in action. Here, game mode is entered while a bundle is absent.

**To test bundle mode**

1. At the console window, type this command:

```
   sys_report_files_not_found_in_paks 1
   ```

That `1` argument tells it to report missing files as log entries instead of warnings or errors.

1. Switch into game mode. A run of Missing from bundle errors comes up.
![[Missing from bundle errors in the console window.]]

1. Type the `loadbundles` command so the level's bundles load.
![[Using the loadbundles command.]]

The error count drops, though a few assets are still absent. The seed-related commands of the [Asset Validation Gem](asset-bundler-asset-validation-gem.md) can help you find them.

1. Reach for the Asset Validation gem's `addseedpath` command to bring in a bundle that's likely missing.

```
   addseedpath levels\milestone2\level.pak
   ```

1. Type the `listknownassets` command.
![[Listing known assets in the console.]]

1. Look the output over. Below, it points to missing button assets.
![[Identifying missing assets in the output.]]

As for those button assets, the bundle was packaged some time back and needs repackaging. Other assets, though, are still absent too.

1. Add the absent assets into the level's seed list.

1. Run the level's [bundling commands](asset-bundler-command-line-reference.md).

1. Drop the bundles into the `Bundles` directory.

1. Type an `assetbundlerbatch assetlists` command, like the one below. Tack on the `--print` argument to inspect the output. The command in the example is one line, broken up here for readability.

```
   assetbundlerbatch assetlists
         --addseed levels\milestone2\level.pak
         --addseed levels\milestone2\milestonecutscene.scriptevents
         --addseed levels\milestone2\hardcodedassetreference.luac
         --print
   ```

1. Confirm the output looks the way you expect.

1. Type the `assetbundlerbatch assetlists` command once more to bundle the assets, this time leaving off the `--print` argument. The example command is one line, broken up here for readability.

```
   assetbundlerbatch assetlists
         --addseed levels\milestone2\level.pak
         --addseed levels\milestone2\milestonecutscene.scriptevents
         --addseed levels\milestone2\hardcodedassetreference.luac
         --platform pc
         --assetlistfile DemoLevelList.assetlist
   ```

Output:

```
   Saving Asset List file to ( G:\P4\dev\DemoLevelList_pc.assetlist )...
   Save successful! ( G:\P4\dev\DemoLevelList_pc.assetlist )
   ```

1. Type an `assetbundlerbatch bundles` command, like the one below.

```
   assetbundlerbatch bundles
         --assetlistfile DemoLevelList_pc.assetlist
         --platform pc
         --outputbundlepath G:\P4\dev\DemoProject\Bundles\milestone2.pak
   ```

Output:

```
   Creating Bundle ( G:\P4\dev\DemoProject\Bundles\milestone2_pc.pak )...
   Bundle ( G:\P4\dev\DemoProject\Bundles\milestone2_pc.pak ) created successfully!
   ```

1. Type the `loadbundles` command to bring the bundles back in, then switch into game mode.
![[All loaded assets are now in bundles.]]

Every asset that loaded on entering game mode now sits in a bundle.

## Bundle game assets in Amazon Lumberyard

### Bundle game assets in Amazon Lumberyard

Amazon Lumberyard supplies a set of tools for bundling assets intelligently and keeping your game's product and source dependencies under control. With them you package only the assets your game project is actually using, shrinking both the deployment footprint and the overall complexity of your product.

| Topic | Description |
| --- | --- |
| [What is the Amazon Lumberyard Asset Bundler?](asset-bundler-overview.md) | Get to know how the Lumberyard Asset Bundler tools operate and how to put them to work in your game project. |
| [Bundle assets for release](asset-bundler-tutorial-release.md) | Find out how to make release builds and use the Asset Bundler to package assets. |
| [Creating Multiple Asset Bundles](asset-bundler-tutorial-multiple-bundles.md) | Find out how to produce several asset bundles for one game project. |
| [Creating Content Patch Bundles](asset-bundler-tutorial-content-patches.md) | Find out how to build delta content patches for games you've shipped. |
| [Migrating to the New Asset Bundler](asset-bundler-migrating.md) | Find out how to move projects from releases earlier than Beta v1.22 onto the new asset bundler system. |
| [Resolving Missing Assets](asset-bundler-assets-resolving.md) | Find out how to track down missing assets and their dependencies. |
| [Verifying Asset Bundles](asset-bundler-assets-verifying.md) | Learn the tools and processes for managing and verifying your game project's assets. |
| [Tagging Asset Files](asset-bundler-file-tagging.md) | Find out how to add and support tags on your asset files. |
| [Asset List Comparison Operations](asset-bundler-list-operations.md) | Learn the AssetBundlerBatch features used to build and compare asset lists when delivering your game project. |
| [Default dependencies](asset-bundler-default-dependencies.md) | Learn about default dependency files and how editing them works. |
| [Asset Bundler Concepts and Terms](asset-bundler-concepts.md) | Look up the concepts and terminology used in asset bundling. |
| [Asset Bundler Command Line Reference](asset-bundler-command-line-reference.md) | Browse the full reference for the commands and options the AssetBundlerBatch tool exposes. |

## Creating Image Processing Presets

### Creating Image Processing Presets

Lumberyard comes with a ready-made set of image processing presets. You apply one by adjusting your source image file names before adding them to your Lumberyard directory for processing. Based on the suffix appended to the file name, Asset Processor turns each into a `.dds` file with specific settings and drops it in the `lumberyard_version\dev\Cache` directory.

Presets can be defined two ways:

**(Recommended method) `ImageCompiler.cpp` and `rc.ini`**
The code that spots a file name suffix match, then points off to another file for the actual settings, lives in `ImageCompiler.cpp`. Those specific settings for the matched suffix are defined in the `rc.ini` file.

**`AssetProcessorPlatformConfig.ini`**
Patterns for file name suffixes are matched in the `AssetProcessorPlatformConfig.ini` file, which then calls functions that process the file according to its matches.

**Topics**
+ [Creating Presets with ImageCompiler.cpp and rc.ini](#asset-pipeline-creating-presets-imagecompiler-rc)
+ [Creating Presets with AssetProcessorPlatformConfig.ini](#asset-pipeline-creating-presets-with-assetprocessorplatformconfig-ini)

### Creating Presets with ImageCompiler.cpp and rc.ini

The snippet below comes from `ImageCompiler.cpp`, found in the `lumberyard_version\dev\Code\Tools\RC\ResourceCompilerImage` directory. Part of this code detects file names ending in `_bump` and then invokes the `presetName` function `defaultBump`, whose settings come from `NormalsFromDisplacement` (defined in `rc.ini`).

```
...
static string AutoselectPreset(const ConvertContext& CC, const uint32 width, const uint32 height, const bool hasAlpha)
{
    const char* const defaultColorchart = "ColorChart";
    const char* const defaultBump       = "NormalsFromDisplacement";
    const char* const defaultNormalmap  = "Normals";
...

const string fileName = CC.config->GetAsString("overwritefilename", CC.sourceFileNameOnly, CC.sourceFileNameOnly);

string presetName;

if (SuffixUtil::HasSuffix(fileName.c_str(), '_', "cch"))
    {
        presetName = defaultColorchart;
    }
    else if (SuffixUtil::HasSuffix(fileName.c_str(), '_', "bump"))
    {
        presetName = defaultBump;
    }
    else if (SuffixUtil::HasSuffix(fileName.c_str(), '_', "ddn"))
    {
        presetName = defaultNormalmap;
    }
...
```

Sitting in the `lumberyard_version\dev\Bin64vc141\rc` directory, the `rc.ini` file carries this setup information:
+ Asset presets for operating systems.
+ Image preset aliases (profile mapping from a legacy preset).
+ Image format settings, such as compression method, pixel format, and so on.
+ Mip map settings.
+ Naming convention presets: Image suffixes such as `_diff`, `spec/refl`, `_disp`, `_ddna`, `_ddn`, `_bump`, `cm/cubemap`, `detail`, and so on.

**Example**
This snippet from the `rc.ini` file defines `NormalsFromDisplacement`. It carries pixel formats per operating system, a maximum texture size, [mip map settings](asset-pipeline-generating-mipmaps.md), colorspace, and the like.

```
...
; converts greyscale texture to normal map, normal map textures (signed BC5)
[NormalsFromDisplacement]
pixelformat=BC5s
;pixelformat:es3=ASTC_5x5
pixelformat:es3=EAC_RG11
;pixelformat:ios=PVRTC4
pixelformat:ios=EAC_RG11
maxtexturesize:es3=1024
maxtexturesize:ios=1024
bumptype=1
powof2=1
mipnormalize=1
mipmaps=1
mipgentype=average
colorspace=linear,linear
filemasks=*_bump*
...
```

To add presets of your own, edit `ImageCompiler.cpp` and `rc.ini`.

**To add your own image processing presets**

1. Using a text editor, open `ImageCompiler.cpp` from the `lumberyard_version\dev\Code\Tools\RC\ResourceCompilerImage` directory.

1. Write in the lines of code that define your new preset.

1. Save `ImageCompiler.cpp` and close it.

1. Using a text editor, open `rc.ini` from the `lumberyard_version\dev\Bin64vc141\rc` directory.

1. Put in your new definition.

1. Fill in the settings for that new definition.

1. Save `rc.ini` and close it.

**Example**
Say you want a line of code that looks for file names ending in `_awesome`; you might drop the following into your `ImageCompiler.cpp`.

```
const char* const defaultAwesomeSuffix    = "AwesomeImage";
```

**Example**

```
else if (SuffixUtil::HasSuffix(fileName.c_str(), '_', "awesome"))
    {
        presetName = defaultAwesomeSuffix;
    }
```

You'd also add a definition of `AwesomeImage` to the `rc.ini` file.

**Example**

```
[AwesomeImage]
pixelformat=BC1
pixelformat:es3=ETC2
pixelformat:ios=PVRTC2
;pixelformat:es3=ASTC_4x4
;pixelformat:ios=ASTC_6x6
rgbweights=ciexyz
powof2=1
mipmaps=1
colorspace=sRGB,auto
;discardalpha=1
filemasks=*_awesome*
```

### Creating Presets with AssetProcessorPlatformConfig.ini

You can also add presets in the `AssetProcessorPlatformConfig.ini` file, which lives in the `lumberyard_version\dev` directory.

**Example**
The snippet below from `AssetProcessorPlatformConfig.ini` lays out two rules, both of which catch a file ending in `_awesome.tiff`. The image is processed once per matching rule, so here a single image would yield several results (assets).

```
...
[RC uitextures]
pattern=.*\.(bmp|gif|jpg|jpeg|tga|png)
params=/imagecompressor=CTSquish /streaming=0
lockSource=false
server=skip
...
```

```
...
[RC special images]
pattern=.*(_awesome)\.tif?
...
```

**To add image processing presets**

1. Using a text editor, open the `AssetProcessorPlatformConfig.ini` file from the `lumberyard_version\dev` directory.

1. Write in the lines of code that define your new preset.

1. Save the file and close it.

## Asset IDs and File Paths

### Asset IDs and File Paths

Turn to this section if your work as a game engineer involves porting legacy game code or authoring fresh code and tools.

### File Path Aliases versus Asset IDs

Every file the game runtime reaches goes through an interface that lets file paths be aliased by name. For instance, the alias `@ROOT@` stands for the root directory holding the `bootstrap.cfg` file. To open a file sitting in the root directory, there's no need to navigate to that directory or fall back on the current working directory. Just pass the file name, like `@root@/filename.cfg`, and the various Lumberyard subsystems will resolve the alias correctly.

Among the other aliases on offer are these:
+ `@log@` – Holds forensic data: crash reports, logs, traces, performance dips, and unit-test output.
+ `@cache@` – Holds throwaway data that may be wiped anytime and isn't meant to survive.
+ `@user@` – Holds data meant to carry over between users. Be aware that certain operating systems may sync this to the cloud, as with user preferences.
+ `@assets@` – Where the asset cache lives. This one is the default when no alias is given, so you'll seldom need to spell it out.
+ `@devroot@` – Top of your development tree, home to the editable `engineroot.txt` file. Many game projects share this file, and the editor and other tools draw on it.
+ `@devassets@` – Top of your game's source asset directory, drawn on by the editor and tools.

Here are some examples of asset IDs:

```
textures/mytexture.dds
objects/rain/droplet.cgf
gamedata.xml
levels/mainlevel/mainlevel.xml
```

These next examples are file paths, not asset IDs:

```
@assets@/textures/mytexture.dds

@root@/system.cfg
C:\dev\mystuff.txt
\\networkdrive\somefile.dat
```

The example below is invalid because it wrongly assumes the asset cache shares the game's name and sits as a child folder under the root directory. That doesn't hold on every operating system:

****

| --- |
| @root@/GameName/textures/mytexture.dds |

When you reference assets at runtime, always go through the asset ID. Never put `@assets@` or the game name ahead of an asset ID, and never glue custom strings onto one. Think of an asset ID as immutable data pointing to a specific asset, not as a string. For instance, store `textures/mytexture.dds`, not `gems/rain/mytexture.tif`.

The `FileIO` interface, reachable through `gEnv->pFileIO`, can resolve aliased names into full paths should you need to feed an external disk-loading tool such as `Qt QFile()`. You should hardly ever need this at runtime. Going this route costs your system remote asset access and live reloading.

### Converting Asset IDs to Full Paths

When you write a new editor tool or port one over from a legacy system, hold onto the boundary between game code and editor code. Game code can't work with asset IDs, so fetching the game path or gluing game names onto path names is off-limits. Game code and game modules also lack any source control access, so leaning on the game to figure out where files belong won't work.

Instead, build your editor code so the editor is the one deciding where files get saved, and optionally loaded from, and so it talks properly to source control and the asset processing system. (The bookkeeping around version control and asset compilation belongs to the editor tool, never to the game.)

These utilities and guidelines are offered to smooth the way:
+ Keep nothing but asset IDs for every source asset. Say you're writing a file that points at other files; don't bake `C:\lumberyard_version\dev\MyGame\myasset.txt` into that file's data. Save the asset ID instead, namely `myasset.txt`.
+ When you're inside an editor tool, link against EditorCore and then proceed as follows:
  + `#include <PathUtil.h>`
  + Call `Path::FullPathToGamePath(string)` to convert any full path into a game asset ID automatically.
  + Call `Path::GamePathToFullPath(string)` to convert any asset ID into a full source asset name.
  + Call `Path::GetEditingGameDataFolder` to see where to save files that do not exist yet, such as for a **File Save** dialog.
+ If you are working in a new system that does rely on legacy systems, you can use an EBus, which has the same functionality as described above. For more information about the EBus, see [Event Bus (EBus)].
  + `#include <AzToolsFramework/API/EditorAssetSystemAPI.h>`
  + Call EBus messages `ConvertFullPathToRelativeAssetPath` and `ConvertRelativeAssetPathToFullPath` to convert back and forth.
  + Call EBus messages `GetAbsoluteDevGameFolderPath` to get the game directory for **File Save** dialogs. Use this only when you do not have an asset ID already, such as in the case of new files.

As a worked example, the steps below build a tool that lists every available asset of type `sprite`:

**To make a list of available sprite assets**

1. Lean on the `gEnv->pCryPak` file-finding functions to hunt down all asset IDs. Usually, since `@assets@` is assumed, only the directory name or extensions are required, though aliases are accepted.

1. With the asset ID list in hand, call `GamePathToFullPath` or `ConvertRelativeAssetPathToFullPath` to turn the list into full source names.

1. Show the appropriate name in the UI, whether the real source name or the output name.

1. To edit the file, check it out of source control by its source name.

1. To save the file, make sure you write to the source name and not the target name.

1. Once the asset compiler recompiles the asset, it notifies you with the asset ID. Be sure to compare the incoming name against this asset ID.

### Live Update Messages

When you're on a PC or connected to VFS, the Asset Pipeline's live update messages are yours to watch for, letting you reload assets as soon as those messages land.

To set that up, do the following:
+ `#include <IAssetSystem.h>`
+ Subscribe a listener to the `AssetSystemBus`. Subscribers connect by way of the CRC of the file extensions they care about. Search for `"AssetChanged"` to find examples scattered across various systems.

Here's an example: `BusConnect(AZ_CRC("dds")); // Be notified of all DDS file changes.`

The live reload notification you receive carries an asset ID. If you're inside a thread-sensitive module, consider queueing the request to handle later.
