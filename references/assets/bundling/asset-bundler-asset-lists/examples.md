# AssetBundler assetLists: Examples

<a id="source-examples-1"></a>

Throughout the following examples, take it that the `testFile.seed` seed list exists and that the `pc`, `ios`, and `es3` platforms are enabled.

**Example Display default assets**
 Show which asset lists the seed lists for the Lumberyard Engine and enabled Gems would build for a project's default platforms:

```
Bin64vc141\AssetBundlerBatch.exe assetLists --addDefaultSeedListFiles --print
```

**Example Display asset lists for default platforms**
 Feed in an asset list and the project's default platforms to show that asset list's contents:

```
Bin64vc141\AssetBundlerBatch.exe assetLists --assetListFile assetListFile.assetlist --print
```

**Example Create an asset list and debug file from a seed list**
 Build an asset list `testList_pc.assetlist` and debug data `testList_pc.assetlistdebug` out of the `testFile.seed` seed list:

```
Bin64vc141\AssetBundlerBatch.exe assetLists --assetListFile testList.assetlist ^
    --seedListFile testFile.seed ^
    --platform pc ^
    --generateDebugFile
```

**Example Display asset list contents for a platform**
 Show the contents of the `testList_pc.assetlist` file:

```
Bin64vc141\AssetBundlerBatch.exe assetLists --assetListFile testList.assetlist --platform pc --print
```

**Example Regenerate asset lists from a seed list**
Rebuild every asset list from the `testFile.seed` seed list, overwriting the `testList_pc.assetlist` file should it exist:

```
Bin64vc141\AssetBundlerBatch.exe assetLists --assetListFile testList.assetlist --seedListFile testFile.seed --allowOverwrites
```
