# Resolving Missing Assets, Using The Asset Validation Gem To Verify Seeds, Asset Bundler Concepts And Terms

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Resolving Missing Assets; Using the Asset Validation Gem to Verify Seeds; Asset Bundler Concepts and Terms.

## Resolving Missing Assets

### Resolving Missing Assets

Once your Lumberyard game has been built and packaged, you'll want to check often that the packages hold every asset they call for. For how to check your asset bundles, see [Verifying that Bundles Contain Required Assets](asset-bundler-assets-verifying.md).

After you spot an asset that may be missing, you'll want to fold it back in so it stops being absent from the next bundled package of your game.

An asset gone missing from a bundle tends to fall into one of these buckets:
+ **A missing product dependency** – An asset that points at another asset yet never declared it as a product dependency, or whose referenced asset got dropped during the [asset list comparison process](asset-bundler-list-operations.md).
+ **A hardcoded file load** – Assets pulled in by path or by asset ID straight from C++.
+ **A false positive** – An asset that looked missing from a bundle but actually goes unused. You might, for example, have an editor-only asset that seems absent yet is never loaded or used by your game's launcher.

Work through each of these possibilities in turn to fix the missing asset.

### Missing Product Dependencies

A missing asset may have come in as a reference from Lumberyard or from how your game code works with another asset. For those cases, emitting a fresh product dependency clears the problem up.

### Finding the Asset Reference

To pin down where the asset reference comes from, give these approaches a go:
+ Run the Asset Processor Batch's [missing dependency scanner](asset-bundler-missing-dependency-scanner.md).
+ Debug the file load by means of these techniques:
  + Drop in breakpoints where you can
  + Sprinkle in extra `print` commands
  + Play with your game in various ways to learn what sets off the missing asset's load.

For a clue about where to begin debugging, keep in mind that the bulk of file loading passes through `lumberyard_version\dev\Code\CryEngine\CrySystem\CryPak.cpp` by way of `CCryPak::FOpen` and `CCryPak::GetFileData`. Dropping breakpoints there or adding debug logic (such as `printf` statements) can reveal what's kicking off the asset load you're chasing.

### Finding the Builder to Update

Hunt down the job that turns out the asset referencing your missing one. From there you can adjust that generated asset so it emits the missing asset as a product dependency. Where the generated asset comes from is plain when its file extension maps to a known builder.

When the source of the generated asset isn't plain, the asset database can give you the answer.

**To look up a job that generates an asset**

1. Within the **Products** table, look up the asset you're updating to emit a dependency. In the example below, a material is searched for with [DB Browser for SQLite] to dig through the asset database:
![[Searching for an asset in the Products table.]]

1. Take the `JobPK` value over to the **Jobs** table and look it up, as shown here:
![[Looking up a value in the asset database Jobs table.]]

1. Search your code base for the `JobKey` or `BuilderGuid`.

### Updating the Builder to Emit the Dependency

With the builder that emits the product lacking its dependency now identified, go update it. See [Declare Product Dependencies](asset-builder-custom.md#asset-builder-custom-create-builder-class-optional-declare-product-dependencies) for more.

### Hardcoded File Loads

For missing assets stemming from hardcoded file loads, locate where the file gets loaded in code and then settle on a fix.

### Finding the File Load

These are the techniques we suggest for tracking a hardcoded file load down:

1. Setting breakpoints in code.

2. Adding more log messages to the code base.

3. Running a "find in files" search for strings tied to the missing asset.

See [Finding the Asset Reference](#asset-bundler-assets-resolving-finding-the-asset-reference), earlier on this page, for more.

### Resolving the Missing Asset

To clear a missing asset that comes from a hardcoded file load, weigh these options:
+ **Remove the hardcoded load** – By having the relevant builders emit assets as product dependencies, your seed lists end up with fewer files and grow easier to maintain.
+ **Add as seed** – When you can't or would rather not swap out the hard-coded asset load, add the referenced file to your game's seed list as a seed. Since that touches only data and skips a recompile, it's a useful move later in development and keeps code changes minimal. To learn how to add the referenced file to your game's seed list as a seed, see the [Lumberyard Asset Bundler Command-Line Tool Reference](asset-bundler-command-line-reference.md).
+ **Use the Wildcard Dependency System** – If relative path loads or wildcard path loads are in play, declare the dependencies inside a dependencies file. The next section explains how.

#### Using the Wildcard Dependency System to Resolve Path Loads

As you [migrate](asset-bundler-migrating.md) a Lumberyard project toward seeds, or toward emitting a dependency for each referenced asset, two situations stay beyond what seeds can cover: an optional relative path load and a wildcard path load. When a bundle drops an asset that loaded in one of those two ways, reach for wildcard dependencies to recover it.

For runtime systems that locate product files through path juggling or by scanning directories, track the dependencies by declaring them inside a `*_Dependencies.xml` file. The core engine's dependencies, for example, live in the `lumberyard_version\dev\Engine\Engine_Dependencies.xml` file. The format a dependencies file uses is:

```
<EngineDependencies versionnumber="1.0.0">
    <Dependency path="*.ent" />
</EngineDependencies>
```

Here `path` holds a relative path to a product file and relies on plain glob searching. An asterisk (`*`) stands in for any number of characters. Glob searches don't handle single-character wildcards. Whatever files turn up get recorded as dependencies.

Once you've added a new `*_Dependencies.xml` file, list an entry for the referenced file in a seed list so dependency tracking stays complete. The core `Engine_Dependencies.xml` file already sits in the default seed list.

### False Positives

Some assets and asset references serve only the editor or the launchers during development; they never reach release builds. So any asset that's missing from bundles yet goes unused in release builds can be treated as a false positive.

### Removing False Positives From Missing Asset Scanning Results

Once you've confirmed an asset goes unused in your release builds, the file tagging system lets you tag it so future scans skip over it. See [Using the File Tagging System to Include or Exclude Assets](asset-bundler-file-tagging.md) for more.

## Using the Asset Validation Gem to Verify Seeds

### Using the Asset Validation Gem to Verify Seeds

With a seed list built but the assets not yet bundled, the Asset Validation gem lets you confirm that asset loads trace back to seeds. That gem layers a group of seed-related commands onto the Lumberyard console command window, and you can lean on them to be sure every asset you mean to bundle has a seed.

One such command, *seedmode*, switches seed mode on. With seed mode active, each time an asset file loads, Lumberyard walks the dependency graph out from the freshly loaded asset until it reaches a seed for it. Find no seed, and an error message pops up — a heads-up that the loaded file won't make it into a bundle if you bundle using the seeds you supplied for this validation session.

Throughout development, lean on seed mode so that newly added assets get bundled properly and ride along in the shipping build of the game.

**Note**
When you've already got bundles to test, reach for *bundle mode* in place of seed mode. See [Using Bundle Mode to Test Bundles](asset-bundler-bundle-mode.md) for more.

### Prerequisites

[Enable](gems-system-using-project-configurator.md) the Asset Validation gem on your game project, then [build](game-build-intro.md) that project.

### Seed Mode Commands

While running your game from Lumberyard Editor or the launcher, you have these console commands at hand:
+ **seedmode** – Switches the reporting system on or off.
+ **addseedpath** *<Relative cache path to an asset>* – Folds the named asset and all its dependencies into your dependency graph as a seed, so they stop being flagged as missing. With `addseedpath` you can try out which assets ought to join your seed list for packaging.

**Example**

```
  addseedpath levels\startergame\level.pak
  ```
+ **removeseedpath** *<Relative cache path to an asset>* – Drops an asset out of the dependency graph.
+ **listknownassets** – Prints out every asset in your current dependency graph.
+ **addseedlist** *<Relative source path to a seed list>* – Folds every seed in the named seed list into your known dependency graph. Since the path is a source path, it's relative to the `lumberyard_version\dev` directory.

**Example**

```
  addseedlist Engine\SeedAssetList.seed
  ```
+ **removeseedlist** *<Relative source path to a seed list>* – Pulls every asset of a seed list back out of your graph.
+ **printblacklisted** – Turns the display of approved assets in the system on or off. Certain assets — shaders among them — load at runtime and stay out of your dependency graph. By design, shaders ship in a `.pak` file of their own, don't appear in the dependency graph, and don't need the system to report them. Even so, `printblacklisted` lets you force shaders or other approved asset types into the dependency graph.

### Using Seed Mode

The walkthrough below shows how seed mode helps troubleshoot a level that's short some assets.

**To test seed mode**

1. At the Lumberyard console, type the `seedmode` command. Asset validation kicks off.

```
   seedmode
   [CONSOLE] Executing console command 'seedmode'
   (AssetValidation) - Asset Validation is now on
   ```

1. Switch into game mode. In the console, seed mode flags a string of Asset not found in seed graph errors.
![[Asset not found in seed graph errors in the Lumberyard console window.]]

1. Leave game mode.

1. Run the `addseedpath` command to fold in the missing asset file. Here the command used is `addseedpath levels\milestone2\level.pak`.

1. Re-enter game mode. The Asset not found errors are gone.
![[Using the addseedpath command in the Lumberyard console window.]]

### Handling Missing Asset Errors

Should seed mode flag an asset as missing, the asset may be one of these:
+ Part of a list you've yet to add into the graph.
+ An asset that has to be added as a dependency of another asset already in the level.
+ An asset that has to be a seed in its own right.

For more, see [Find and Fix Missing Asset References].

## Asset Bundler Concepts and Terms

### Asset Bundler Concepts and Terms

The terms and concepts gathered below pertain to working with the Lumberyard Asset Bundler:

**Asset ID**
Every product asset gets an Asset ID. That identifier pairs the source asset's UUID with a sub ID, and the combination singles out one product uniquely. Sub IDs normally come from an asset builder. For a build to run correctly, they have to stay stable and stay mutually exclusive. Each product is meant to carry one unchanging, distinct sub ID. You'll find the Asset ID data structure defined in `dev\Code\Framework\AzCore\AzCore\Asset\AssetCommon.h`. See also **Source GUID**.

**Asset Browser**
Shipped as part of the Lumberyard Editor, the Asset Browser program surfaces the current state of your assets. It lets you navigate a set of assets — for instance, following which assets are already processed and which are still pending.

**Asset Bundle**
Grouping a set of product assets into a single compressed file gives you an asset bundle. You mount that bundle in a Lumberyard game so the assets can be loaded and used at runtime. Bundles take the form of `.pak` files, which adopt CryEngine's `.pak` format — a format much like `.zip`.
For more information, see [Creating a Custom Asset Builder](asset-builder-custom.md).

**Asset List**
Information about product assets is held in an asset list, which the Asset Bundler generates. Part of that information is a per-asset fingerprint, combining a modification time with a file hash. You can produce an asset list from seed lists, from individual seeds, or by running comparison operations over other asset lists. The file extension for these is `.assetlist`. See also **Seed** and **Seed List**.

**Builder**
An asset builder is a C++ module tasked with transforming source assets into product assets. For instance, a texture builder might convert a source PNG into a product DDS file. Builders also emit metadata about both source and product assets, dependencies among it.
For more information, see [Creating a Custom Asset Builder](asset-builder-custom.md).

**Copy Job**
A copy job is asset-processing work that copies a source asset into the cache without altering it. Two paths lead to copy jobs:
+ While authoring a builder. If that builder emits a source asset as its product, the Asset Processor copies the source into the cache.
+ When extra asset-processing rules are defined in `AssetProcessorPlatformConfig.ini`. Those added rules can carry copy jobs and serve to copy many file types into the cache.
The better practice is to author an Asset Builder for your assets so you can attach product dependencies. Adding copy jobs to `AssetProcessorPlatformConfig.ini` is easy, but later forgetting to update those files for dependencies is just as easy.

**Leaf Asset**
A product asset that nothing else among the product assets depends on earns the label "leaf." See also **Product Dependency**.

**Product Asset**
A product asset is the game content actually loaded and used in the runtime game. It's generated out of a source asset during asset processing via a builder, and it's commonly a modified take on the source — say, image content compressed and otherwise tuned for runtime. Product assets carry references to their product dependencies. See also **Source Asset**.
Run a game on the Lumberyard asset system and only product assets are reachable; the source assets aren't. That applies whether the game runs in the Lumberyard Editor or in a platform-specific launcher. Packaging a game with the Asset Bundler bundles product assets only. Product assets surface only out of the asset cache or out of asset bundles.
With slices, bear in mind that only dynamic slices work at run-time. Slices that aren't dynamic should be left out of bundles, product assets though they may be.
For more information about the asset life cycle, see [Working with the Asset Pipeline and asset files](asset-pipeline-intro.md).

**Product Dependency**
When one product asset references another product asset, you have a product dependency. At bundling time, the referencing asset and the referenced asset both belong in the bundle. The dependency forms by referencing the Asset ID of the product asset. See also **Source Dependency**.
Product dependencies matter mainly while packaging and bundling assets. Once they're set, bundling collapses to "ship game level 1 and everything it references." Picture a character spawned through a dynamic slice. The character has a model, the model has a material, and the material has a texture. Here the material won't work unless the texture loads, so the material carries a product dependency on the texture. The model won't work without the material loaded, so it carries a product dependency on the material. The character won't work without the model loaded, so the character's dynamic slice carries a product dependency on the model. When bundling, include the character and you can count on every dependency tagging along.

**Root Folder**
The root-folder concept comes down from CryEngine. On startup, a Lumberyard application brings up and initializes a collection of modules — code libraries — that back the application's gems. Legacy modules like `bootstrap.cfg` and `engine.cfg` load out of the root folder, while newer AZ modules load out of the assets folder.
For more information, see [Programming with Gems](gems-system.md).

**Runtime**
The runtime is the term for a standalone game. You can run it through a platform-specific launcher — a console, for example — or inside the Lumberyard Editor. A runtime leans on the Lumberyard asset system to reach only the product assets bundled with the game.

**Scan Folder**
During game runtime, scan folders get scanned for assets. You designate a set of scan folders in the `AssetProcessorPlatformConfig.ini` file, and they're defined as the Asset Processor starts. Once runtime is underway, you can't add, remove, or rename them.

**Seed**
A seed is simply a product asset that's been added to a seed list. Flagging a product asset as a seed can make bundling assets — or mounting them into a game runtime — more efficient. Seeds also help when you validate or debug an asset bundle, such as running "seed mode" in the Asset Validation Gem to trace asset dependencies. See also **Seed List**.

**Seed List**
A seed list is a `.seed` file that gathers a collection of seeds for the bundling system to drop into an asset list. Seed lists also serve as the basis for asset dependency charts. See also **Asset List File**.
For simple game packages, seed lists pair naturally with level files. Say your game has three levels: Levels 1 and 2 are production, the third is the development test level. You want to ship the game with the two production levels plus everything they reference. Using the Asset Bundler, you can create a `MyGame.seed` asset list file and then add your Level 1 and Level 2 product assets to it as seeds.

**Source Asset**
A source asset is a copy of an asset that hasn't yet been bound to any specific product. To work on one, you edit the source asset, then run an asset builder to turn out the product-specific instance. Writing edit-time code, you might need to reach editor-only product assets or source assets: when your logic actually edits a file, use the source asset; when it only reads the file, use the editor-only product asset in the asset cache. Source assets are kept in the source asset folder, usually under `dev\ProjectName\`.

**Source Dependency**
A source dependency arises when one source asset references another source asset. Each source asset lists its dependencies by referencing the ID of the source asset it needs. See also **Product Dependency**.
Broadly, source dependencies matter during edit-time content creation and while building out tools pipelines. They come up in these scenarios:
+ When an asset changes, every asset depending on it has to be updated.

No asset will process until all of the source assets it depends on have finished processing.
Take, for instance, working with models and materials, where model source assets depend on material source assets — yet the model's product asset needs no matching product asset for the material. Here the relevant material has to be generated before the model source asset, an FBX file, is processed into its product, a CGF file.

**Source GUID**
A source GUID serves to identify assets. It's generated by hashing the source asset file's path taken relative to the scan folder. The value is technically a UUID, though it's routinely called a GUID. See also **Asset ID**.
Source assets belong to a gem, and source GUIDs are unique inside a gem's set of assets. Source assets from different gems can end up with the same GUID when their relative path, file name, and extension all match. Reference a source GUID and the file from the highest-priority scan folder is what every query returns and what gets copied into the cache.

**Relative Paths**
Several Lumberyard tool operations accept relative paths as inputs. Relative paths come in two types:
+ Cache-relative paths – These tell various systems where pre-processed assets sit in your asset cache. Each Lumberyard tool that consumes cache-relative paths anchors them to a different subdirectory of the asset cache. For example, drop the platform and project from the absolute path `C:\Lumberyard\dev\Cache\SamplesProject\pc\samplesproject\levels\samples\advanced_rinlocomotion\level.pak` and the cache-relative path becomes `levels\samples\advanced_rinlocomotion\level.pak`.
+ Engine-root-relative paths – These name files located in directories under `C:\Lumberyard\dev\`. For example, an engine-root-relative path can express the location `C:\Lumberyard\dev\SamplesProject\textures\UIEditor_Sample\ButtonNormal.tif` as `SamplesProject\textures\UIEditor_Sample\ButtonNormal.tif`.
For more information, see [Asset IDs and File Paths](asset-pipeline-developers.md).
