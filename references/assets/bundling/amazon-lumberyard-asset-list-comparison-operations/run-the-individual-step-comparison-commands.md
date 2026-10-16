# Amazon Lumberyard Asset List Comparison Operations: Run the individual step comparison commands

<a id="source-run-the-individual-step-comparison-commands"></a>

1. Open a command prompt and change into the folder holding your output asset list files. Run the command below:

```
   AssetBundlerBatch.exe compare ^
   --comparisonType delta ^
   --firstAssetFile  mygame_v1_pc.assetlist ^
   --secondAssetFile mygame_v2_pc.assetlist ^
   --output multistep_delta.assetlist ^
   --print
```

Here, on the strength of `comparisonType 0` — the delta comparison type — the files already in the v1 asset list, `fileA.txt` and `fileB.txt`, get removed. The output you see should come out along these lines:

```
   Printing assets from the comparison result {PATH TO YOUR LUMBERYARD ROOT HERE}\dev\multistep_delta_pc.assetlist.
   ------------------------------------------
   - filee.cfg
   - do-not-add-me.txt
   - filec.txt
   - filef.cfg
   Total number of assets (4).
   ---------------------------
   Saving results of comparison operation...
   Save successful!
```

1. At the prompt, run this command to drop from the asset list whichever files the inclusion list doesn't carry:

```
   AssetBundlerBatch.exe compare ^
   --comparisonType intersection ^
   --firstAssetFile include_pc.assetlist ^
   --secondAssetFile multistep_delta_pc.assetlist ^
   --output multistep_include.assetlist ^
   --print
```

In this step, the file `do-not-add-me.txt` drops out because it's absent from the generated inclusion list, by way of the intersection comparison (`comparisonType 2`). What prints out should resemble the following:

```
   Printing assets from the comparison result {PATH TO YOUR LUMBERYARD ROOT HERE}\dev\multistep_include_pc.assetlist.
   ------------------------------------------
   - filec.txt
   - filee.cfg
   - filef.cfg
   Total number of assets (3).
   ---------------------------
   Saving results of comparison operation...
   Save successful!
```

1. To strip out anything that isn't a text (`.txt`) file from the asset list, run this command:

```
   AssetBundlerBatch.exe compare ^
   --comparisonType filepattern ^
   --filePatternType 0 ^
   --filePattern *.txt ^
   --firstAssetFile multistep_include_pc.assetlist ^
   --output multistep_filepattern.assetlist ^
   --print
```

This time both `.cfg` files drop out because neither matches the file pattern, by way of the file pattern comparison (`comparisonType 4`). Your output should turn out similar to this:

```
   Printing assets from the comparison result {PATH TO YOUR LUMBERYARD ROOT HERE}\dev\multistep_filepattern_pc.assetlist.
   ------------------------------------------
   - filec.txt
   Total number of assets (1).
   ---------------------------
   Saving results of comparison operation...
   Save successful!
```


Prerequisites: [owning section or bus context](asset-list-delta-comparison-operation.md).
