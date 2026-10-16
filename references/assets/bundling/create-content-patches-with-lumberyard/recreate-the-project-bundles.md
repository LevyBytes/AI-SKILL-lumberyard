# Create content patches with Lumberyard: Recreate the project bundles, Simulate user scenarios, Simulate the v1 to v2 patch experience

<a id="source-recreate-the-project-bundles"></a> <a id="source-simulate-user-scenarios"></a> <a id="source-simulate-the-v1-to-v2-patch-experience"></a>

In this step you'll version your old asset lists, generate fresh asset lists reflecting the level changes, and create two content packs: one to hand existing copies of the game as a patch, and one for directly downloading the latest version.

**Note**
For the bulk of game updates, only your game assets' content changes. When you step up to a new Lumberyard version and push an update, regenerate all of the existing content — engine assets and auxiliary content included — to make sure it's all properly updated.

1. Open a console and move to the Lumberyard root directory at `lumberyard_dir\dev`.

1. Tack a version identifier onto the existing `dlc_level2_all_pc.assetlist` asset list:

```
   move dlc_level2_all_pc.assetlist dlc_level2_v1_all_pc.assetlist
```

1. Generate a new asset list `dlc_level2_v2_all_pc.assetlist` out of the `dlc_level2.seed` file:

```
   Bin64vc141\AssetBundlerBatch.exe assetLists --seedListFile dlc_level2.seed --assetListFile dlc_level2_v2_all.assetlist
```
**Note**
There's no need to touch the `dlc_level2.seed` file here, since only the level's dependencies have changed — nothing about the asset itself that serves as the seed.

1. Compute the *delta* of the assets across the v1 and v2 contents. Taking a delta captures everything that changed between the two versions and turns it into a patch:

```
   Bin64vc141\AssetBundlerBatch.exe compare --comparisonType delta ^
       --firstAssetFile dlc_level2_v1_all_pc.assetlist ^
       --secondAssetFile dlc_level2_v2_all_pc.assetlist ^
       --output dlc_level2_v1_to_v2_patch.assetlist
```

1. Strip the starter game and engine assets out of `dlc_level2_v2_all_pc.assetlist` and generate a new asset list holding only the latest required `level2` assets:

```
   Bin64vc141\AssetBundlerBatch.exe compare --comparisonType complement ^
       --firstAssetFile startergame_pc.assetlist ^
       --secondAssetFile dlc_level2_v2_all_pc.assetlist ^
       --output dlc_level2_v2.assetlist
   Bin64vc141\AssetBundlerBatch.exe compare --comparisonType complement ^
       --firstAssetFile engine_pc.assetlist ^
       --secondAssetFile dlc_level2_v2_pc.assetlist ^
       --output dlc_level2_v2.assetlist ^
       --allowOverwrites
```

1. Build two new bundles, one for the patch and one for the new full distribution:

```
   Bin64vc141\AssetBundlerBatch.exe bundles --assetListFile dlc_level2_v1_to_v2_patch.assetlist --outputBundlePath dlc_level2_v1_to_v2_patch.pak
   Bin64vc141\AssetBundlerBatch.exe bundles --assetListFile dlc_level2_v2_pc.assetlist --outputBundlePath dlc_level2_v2.pak
```
**Important**
Hold off on copying either file into the release folder just yet. The next section covers testing each bundle to confirm it carries the correct content and loads as expected.

### Simulate user scenarios

Now you're set to act out two scenarios: players who hold v1 of your game but upgrade to v2, and players who download v2 for the first time.

### Simulate the v1 to v2 patch experience

1. Open a console and move to the Lumberyard root directory.

1. Copy the content patch into your release:

```
   copy dlc_level2_v1_to_v2_patch_pc.pak %USERPROFILE%\StarterGameRelease\startergame
```

1. Launch the starter game and check whether the new 1x1 box shows up in the level2 scene.

```
   %USERPROFILE%\StarterGameRelease\release\StarterGameLauncher.exe +map level2
```

When the content patch applies successfully, the scene you see should resemble the following:
Illustration: A static scene displaying a boulder and an untextured 1x1 box. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-content-patches.md)).


Prerequisites: [owning section or bus context](prerequisites.md).
