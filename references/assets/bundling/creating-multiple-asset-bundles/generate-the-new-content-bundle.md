# Creating Multiple Asset Bundles: Generate the new content bundle, Test the new level in release, Conclusion, Next Steps

<a id="source-generate-the-new-content-bundle"></a> <a id="source-test-the-new-level-in-release"></a> <a id="source-conclusion-1"></a> <a id="source-next-steps"></a>

Over in the [Build and bundle assets for release in Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-tutorial-release.md) walkthrough you turned out a pair of `.pak` bundles for the release. Since the level you just built draws solely on assets that already ship bundled with your game, distributing nothing beyond the genuinely new content is easy. One handy capability that landed in Lumberyard Beta v1.24 and later is shipping a level's data inside its own `.pak` rather than bundling it with the auxiliary game data.

Across this part of the walkthrough you'll assemble a new asset list off the `level2.pak` dependencies, drop any entries already carried in `startergame_pc.pak`, and package the level so it's ready to hand out.

##

1. Build the seed list and asset list for `level2.pak`:

```
   Bin64vc141\AssetBundlerBatch.exe seeds --addSeed levels\level2\level.pak --seedListFile dlc_level2.seed
   Bin64vc141\AssetBundlerBatch.exe assetLists --seedListFile dlc_level2.seed --assetListFile dlc_level2_all.assetlist
```

1. Compute the *complement* of the assets across `startergame_pc.assetlist` from the earlier walkthrough and `dlc_level2_all_pc.assetlist`. That yields a fresh asset list holding only the game content unique to `level2`.

```
   Bin64vc141\AssetBundlerBatch.exe compare --comparisonType complement ^
       --firstAssetFile startergame_pc.assetlist ^
       --secondAssetFile dlc_level2_all_pc.assetlist ^
       --output dlc_level2.assetlist
```
**Important**
Here the order in which you supply `--firstAssetFile` and `--secondAssetFile` is required. A complement comparison keeps whatever sits in `secondAssetFile` that isn't referenced in `firstAssetFile` — not the reverse. Every detail is in [Amazon Lumberyard Asset List Comparison Operations](../amazon-lumberyard-asset-list-comparison-operations/asset-list-delta-comparison-operation.md).

1. Compute the *complement* of the assets across `engine_pc.assetlist` from the earlier walkthrough and `dlc_level2_pc.assetlist`. Doing that pulls engine-specific content out of the `level2` assets.

```
   Bin64vc141\AssetBundlerBatch.exe compare --comparisonType complement ^
       --firstAssetFile engine_pc.assetlist ^
       --secondAssetFile dlc_level2_pc.assetlist ^
       --output dlc_level2.assetlist ^
       --allowOverwrites
```

1. Build the asset bundle for `level2`:

```
   Bin64vc141\AssetBundlerBatch.exe bundles --assetListFile dlc_level2_pc.assetlist --outputBundlePath %USERPROFILE%\StarterGameRelease\startergame\dlc_level2.pak
```

### Test the new level in release

1. Bring up a console and move to the release directory at `%USERPROFILE%\StarterGameRelease`

1. Fire up the new map:

```
   release\StarterGameLauncher.exe +map level2
```

When it all works, a similar scene should appear.

### Conclusion

You've now got a working sample of a PC game release on Lumberyard that pulls from multiple asset bundles. None of these bundles repeat the same files, and the workflow you just ran through mirrors how a downloadable-content system would push fresh content into a title that's already shipped.

### Next Steps

Pick up the next walkthrough in this series to learn how to bundle patch updates rather than wholly new content: [Create content patches with Lumberyard](../create-content-patches-with-lumberyard/prerequisites.md).


Prerequisites: [owning section or bus context](prerequisites.md).
