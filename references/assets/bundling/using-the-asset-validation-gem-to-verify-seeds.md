# Using the Asset Validation Gem to Verify Seeds

<a id="source-using-the-asset-validation-gem-to-verify-seeds"></a> <a id="source-using-the-asset-validation-gem-to-verify-seeds-1"></a> <a id="source-prerequisites"></a> <a id="source-seed-mode-commands"></a> <a id="source-using-seed-mode"></a> <a id="source-handling-missing-asset-errors"></a>

With a seed list built but the assets not yet bundled, the Asset Validation gem lets you confirm that asset loads trace back to seeds. That gem layers a group of seed-related commands onto the Lumberyard console command window, and you can lean on them to be sure every asset you mean to bundle has a seed.

One such command, *seedmode*, switches seed mode on. With seed mode active, each time an asset file loads, Lumberyard walks the dependency graph out from the freshly loaded asset until it reaches a seed for it. Find no seed, and an error message pops up — a heads-up that the loaded file won't make it into a bundle if you bundle using the seeds you supplied for this validation session.

Throughout development, lean on seed mode so that newly added assets get bundled properly and ride along in the shipping build of the game.

**Note**
When you've already got bundles to test, reach for *bundle mode* in place of seed mode. See [Using Bundle Mode to Test Bundles](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-bundle-mode.md) for more.

### Prerequisites

[Enable](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-using-project-configurator.md) the Asset Validation gem on your game project, then [build](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md) that project.

### Seed Mode Commands

While running your game from Lumberyard Editor or the launcher, you have these console commands at hand:
+ **seedmode** – Switches the reporting system on or off.
+ **addseedpath** *&lt;Relative cache path to an asset&gt;* – Folds the named asset and all its dependencies into your dependency graph as a seed, so they stop being flagged as missing. With `addseedpath` you can try out which assets ought to join your seed list for packaging.

**Example**

```
  addseedpath levels\startergame\level.pak
```
+ **removeseedpath** *&lt;Relative cache path to an asset&gt;* – Drops an asset out of the dependency graph.
+ **listknownassets** – Prints out every asset in your current dependency graph.
+ **addseedlist** *&lt;Relative source path to a seed list&gt;* – Folds every seed in the named seed list into your known dependency graph. Since the path is a source path, it's relative to the `lumberyard_version\dev` directory.

**Example**

```
  addseedlist Engine\SeedAssetList.seed
```
+ **removeseedlist** *&lt;Relative source path to a seed list&gt;* – Pulls every asset of a seed list back out of your graph.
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
Illustration: Asset not found in seed graph errors in the Lumberyard console window. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-asset-validation-gem.md)).

1. Leave game mode.

1. Run the `addseedpath` command to fold in the missing asset file. Here the command used is `addseedpath levels\milestone2\level.pak`.

1. Re-enter game mode. The Asset not found errors are gone.
Illustration: Using the addseedpath command in the Lumberyard console window. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-asset-validation-gem.md)).

### Handling Missing Asset Errors

Should seed mode flag an asset as missing, the asset may be one of these:
+ Part of a list you've yet to add into the graph.
+ An asset that has to be added as a dependency of another asset already in the level.
+ An asset that has to be a seed in its own right.

For more, see [Find and Fix Missing Asset References].
