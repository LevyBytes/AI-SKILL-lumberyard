# AssetBundler compare: Examples

<a id="source-examples-3"></a>

**Example Compare to generate a delta**
 Build a new asset list `deltaAssetList.assetlist` from the files that show up in either `firstAssetList_pc.assetlist` or `secondAssetList_pc.assetlist` but not in both:

```
Bin64vc141\AssetBundlerBatch.exe compare --comparisonType delta ^
     --firstAssetFile firstAssetList_pc.assetlist ^
     --secondAssetFile secondAssetList_pc.assetlist ^
     --output deltaAssetList.assetlist
```

**Example Compare based on file path matching**
 Build a new asset list `filePatternAssetList.assetlist` holding only the XML files out of the `assetList_pc.assetlist` file:

```
Bin64vc141\AssetBundlerBatch.exe compare --comparisonType filePattern ^
    --filePatternType 0 ^
    --filePattern "*.xml" ^
    --firstAssetFile assetList_pc.assetlist ^
    --output filePatternAssetList.assetlist
```

**Example Count intersection across multiple asset lists**
Run `intersectionCount` over `engine_pc.assetlist`, `game_pc.assetlist`, and `patch_pc.assetlist` to print the assets turning up 2 or more times across any of those asset lists:

```
Bin64vc141\AssetBundlerBatch.exe compare --comparisonType intersectionCount ^
    --firstAssetFile engine_pc.assetlist,game_pc.assetlist,patch_pc.assetlist ^
    --print
```
