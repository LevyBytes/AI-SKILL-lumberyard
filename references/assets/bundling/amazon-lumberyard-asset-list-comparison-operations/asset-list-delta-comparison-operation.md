# Amazon Lumberyard Asset List Comparison Operations

<a id="source-amazon-lumberyard-asset-list-comparison-operations"></a> <a id="source-amazon-lumberyard-asset-list-comparison-operations-1"></a> <a id="source-asset-list-delta-comparison-operation"></a> <a id="source-asset-list-union-comparison-operation"></a> <a id="source-asset-list-intersection-comparison-operation"></a>

Asset list comparisons are the rules you hand to the `AssetBundlerBatch.exe` tool so it can decide which files belong in — or get left out of — the final bundle asset list. The asset list files use the `.assetlist` suffix and hold a flat list of asset file paths and names. From the Asset Bundler tool, these operations are available:
+ [Delta Comparison Operation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md#asset-bundler-list-operations-delta)
+ [Union Comparison Operation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md#asset-bundler-list-operations-union)
+ [Intersection Comparison Operation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md#asset-bundler-list-operations-intersection)
+ [Intersection Count Comparison Operation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md#asset-bundler-list-operations-intersectioncount)
+ [Complement Comparison Operation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md#asset-bundler-list-operations-complement)
+ [File Pattern Comparison Operation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md#asset-bundler-list-operations-filepattern)

**Note:**

Even though the comparison operations borrow terms from set theory, they don't behave exactly like the real set operations. That's especially so for the [delta comparison operation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md#asset-bundler-list-operations-delta), which keeps a file entry from both sets when one of those copies was modified in the second set. On top of that, file pattern matching isn't a set operation at all.

### Asset List Delta Comparison Operation

Feed this operation two asset list files and it builds an asset list for a bundle holding only the assets you actually need to ship in your release bundle. It's the one to reach for on incremental-update bundles — level delta patches, for instance. To invoke it, run AssetBundlerBatch.exe with a `--comparisonType` value of `0` or `delta`.

To carry out a delta comparison operation, bring up a command prompt and issue the following:

```
AssetBundlerBatch.exe compare ^
--comparisonType delta ^
--firstAssetFile firstAssetList_pc.assetlist ^
--secondAssetFile secondAssetList_pc.assetlist ^
--output deltaAssetList.assetlist
```

The diagram below depicts the delta comparison operation.

Illustration: Diagram showing the inputs and results of a delta comparison operation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md)).

### Asset List Union Comparison Operation

Feed this operation two asset list files and it builds an asset list for a bundle that merges all the assets from both lists. Where a file was changed, the output keeps the modified copy and drops the first list's original. Reach for it when two bundles no longer need to stay separate and ought to fold into one. To invoke it, run AssetBundlerBatch.exe with a `--comparisonType` value of `1` or `union`.

For a union comparison operation, fire up a command prompt and enter this:

```
AssetBundlerBatch.exe compare ^
--comparisonType union ^
--firstAssetFile firstAssetList_pc.assetlist ^
--secondAssetFile secondAssetList_pc.assetlist ^
--output unionAssetList.assetlist
```

The diagram below depicts the union comparison operation.

Illustration: Diagram showing the inputs and results of a union comparison operation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md)).

### Asset List Intersection Comparison Operation

Feed this operation two asset list files and it builds a bundle asset list carrying only the items present in both lists. To invoke it, run AssetBundlerBatch.exe with a `--comparisonType` value of `2` or `intersection`.

To run an intersection comparison operation, launch a command prompt and type the following:

```
AssetBundlerBatch.exe compare ^
--comparisonType intersection ^
--firstAssetFile firstAssetList_pc.assetlist ^
--secondAssetFile secondAssetList_pc.assetlist ^
--output intersectionAssetList.assetlist
```

The diagram below depicts the intersection comparison operation.

Illustration: Diagram showing the inputs and results of a intersection comparison operation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md)).
