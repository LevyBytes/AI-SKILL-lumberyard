# Amazon Lumberyard Asset List Comparison Operations: Run the multiple step comparison command, How multiple comparisons work

<a id="source-run-the-multiple-step-comparison-command"></a> <a id="source-how-multiple-comparisons-work"></a>

You can also fold all of these commands into one. The multiple step command does the same thing as running every prior step's command individually, and it uses variables you name to hold the comparisons' intermediate results.

In this example, the multiple step comparison command runs the 3 comparisons one after another, parking the results in variables that later steps read. The delta comparison of v1 against v2 goes into the `$delta_all` variable, then the intersection comparison runs the inclusion list against asset list `$delta_all`, parking its result in the `$delta_include` variable. Finally, the file pattern comparison runs over every text file held in the `$delta_include` variable. That final command's output ends up in the file `mygame_v1tov2_patch.assetlist`.

To try this approach, open a command prompt and step into the folder where your output asset list files live. Run the command below:

```
AssetBundlerBatch.exe compare ^
--comparisonType delta,intersection,filepattern ^
--filePatternType 0 ^
--filePattern *.txt ^
--firstAssetFile mygame_v1_pc.assetlist,include_pc.assetlist,$delta_include ^
--secondAssetFile mygame_v2_pc.assetlist,$delta_all ^
--output $delta_all,$delta_include,mygame_v1tov2_patch.assetlist ^
--print
```

The command should produce output along these lines:

```
Printing assets from the comparison result {PATH TO YOUR LUMBERYARD ROOT HERE}\dev\mygame_v1tov2_patch_pc.assetlist.
------------------------------------------
- filec.txt
Total number of assets (1).
---------------------------
Saving results of comparison operation...
Save successful!
```

To double-check the operation succeeded, open `mygame_v1tov2_patch.assetlist` in a text editor and confirm nothing but the files you anticipated is listed there.

### How multiple comparisons work

When you run multiple step commands, give each relevant parameter a comma-separated list. Each individual step in the command lines up with its position inside that comma-separated parameter value list.

The earlier example wields three comparison operations. The first two each reference a first and second asset list file, while the last references a file pattern and the first asset file. Broken into its component parts, the multiple step command reads like this:

**Breaking down the process of a single multiple comparison command**

| Command Parameter | Step 1 | Step 2 | Step 3 |
| --- | --- | --- | --- |
| comparisonType | delta | intersection | filepattern |
| firstAssetFile | mygame_v1_pc.assetlist | include_pc.assetlist (temp file) | $delta_include |
| secondAssetFile | mygame_v2_pc.assetlist | $delta_all | N/A |
| filePatternType | N/A | N/A | Wildcard (parameter value 0) |
| filePattern | N/A | N/A | *.txt |
| output | $delta_all | $delta_include | mygame_v1tov2_patch.assetlist |

Read across the table left to right to see the data supplied to each comparison at every step of the process. Read down the table top to bottom to see which parameter each step's command uses.

Prerequisites: [owning section or bus context](asset-list-delta-comparison-operation.md).
