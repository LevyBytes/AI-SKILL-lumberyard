# Amazon Lumberyard Asset List Comparison Operations

<a id="source-asset-list-intersection-count-comparison-operation"></a> <a id="source-asset-list-complement-comparison-operation"></a> <a id="source-asset-list-file-pattern-operation"></a> <a id="source-how-to-perform-multiple-asset-list-comparison-operations"></a> <a id="source-prerequisites"></a>

Feed this operation any number of asset files and it builds a bundle asset list holding only the items that turn up a given number of times across all the asset lists. You can't use this comparison type within a series of comparison rules, and it requires the `--intersectionCount` argument. To invoke it, run AssetBundlerBatch.exe with the `--comparisonType` value of `5` or `intersectionCount`.

To perform an intersection count comparison operation, open up a command prompt and key in this:

```
AssetBundlerBatch.exe intersectionCount ^
--comparisonType intersectionCount ^
--intersectionCount 3 ^
--firstAssetFile firstAssetList_pc.assetlist,secondAssetList_pc.assetlist,thirdAssetList_pc.assetlist ^
--output intersectionCountAssetList.assetlist
```

The diagram below depicts the intersection comparison operation.

Illustration: Diagram showing the inputs and results of a intersection count comparison operation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md)).

### Asset List Complement Comparison Operation

Feed this operation two asset list files and it builds a bundle asset list made of every item in the second list that the first list is missing. It runs much like the delta comparison, except that it skips the file-hash check and won't pull in modified copies of a file present in both lists. To invoke it, run AssetBundlerBatch.exe with a `--comparisonType` value of `3` or `complement`.

To do a complement comparison operation, start a command prompt and run this:

```
AssetBundlerBatch.exe compare ^
--comparisonType complement ^
--firstAssetFile firstAssetList_pc.assetlist ^
--secondAssetFile secondAssetList_pc.assetlist ^
--output complementAssetList.assetlist
```

The diagram below depicts the intersection comparison operation.

Illustration: Diagram showing the inputs and results of a intersection comparison operation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md)).

### Asset List File Pattern Operation

Feed this operation an asset list file plus a file pattern to apply. Any files in the asset list that match the pattern carry over into the output asset list. To invoke it, run AssetBundlerBatch.exe with a `--comparisonType` value of `4` or `filepattern`.

For a file pattern comparison operation, pull up a command prompt and submit the following:

```
AssetBundlerBatch.exe compare ^
--comparisonType filepattern ^
--filePatternType 0 ^
--filePattern "*.xml" ^
--firstAssetFile assetList_pc.assetlist ^
--output filePatternAssetList.assetlist
```

**Note:**

The previous command picks files carrying the `.xml` suffix for inclusion. Swap it out for whatever wildcard- or regex-based file pattern you want to use for the comparison.

The diagram below depicts the file pattern comparison operation.

Illustration: Diagram showing the inputs and results of a file pattern comparison operation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md)).

### How to Perform Multiple Asset List Comparison Operations

What follows walks through creating an asset list for a game patch that carries only modified and updated text (`.txt`) file content. Along the way, it also checks the asset list's contents against an inclusion list produced as the result of an intersection comparison.

The diagram below maps out the comparison process and the outputs for this example.

Illustration: Diagram that shows the use of multiple comparison rules to include only specific assets in your release bundle. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-bundler-list-operations.md)).

### Prerequisites

Before tackling the procedures in this tutorial, make sure you have the following in place:
+ An installed and configured copy of Amazon Lumberyard v1.22 or later. [Download the latest version of Amazon Lumberyard].
+ A Lumberyard game project ready to build and compile. The Starter Game sample works fine if you don't have a game project of your own. [Learn more about the Starter Game sample project.](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-level-starter-game.md).


Prerequisites: [owning section or bus context](asset-list-delta-comparison-operation.md).
