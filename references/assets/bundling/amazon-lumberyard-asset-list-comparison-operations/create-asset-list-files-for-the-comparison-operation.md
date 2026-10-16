# Amazon Lumberyard Asset List Comparison Operations: Create asset list files for the comparison operation

<a id="source-create-asset-list-files-for-the-comparison-operation"></a>

Build the `.seed` and `.assetlist` files your comparisons will use.

1. Open a command prompt, switch into whatever directory holds your output asset list files, and run the command below to create your initial seed list:

```
   AssetBundlerBatch.exe seeds ^
   --addSeed FileA.txt,FileB.txt,FileC.txt,FileD.txt,FileE.cfg,FileF.cfg ^
   --seedListFile include-list.seed
```

1. To create your asset list out of the seed list, run this command:

```
   AssetBundlerBatch.exe assetlists ^
   --seedListFile include-list.seed ^
   --assetListFile include-list.assetlist
```

1. To create your v1 seed file, run this command:

```
   AssetBundlerBatch.exe seeds ^
   --addSeed FileA.txt,FileB.txt ^
   --seedListFile mygame_v1.seed
```

1. To create your v1 asset list file, run this command:

```
   AssetBundlerBatch.exe assetlists ^
   --seedListFile mygame_v1.seed ^
   --assetListFile mygame_v1.assetlist
```

1. To create your v2 seed file, run this command:

```
   AssetBundlerBatch.exe seeds ^
   --addSeed FileA.txt,FileB.txt,FileC.txt,fileE.cfg,fileF.cfg,do-not-add-me.txt ^
   --seedListFile mygame_v2.seed
```

1. To create your v2 asset list file, run this command:

```
   AssetBundlerBatch.exe assetlists ^
   --seedListFile mygame_v2.seed ^
   --assetListFile mygame_v2.assetlist --print
```

Thanks to the --print flag, this last command should produce output along these lines:

```
Printing assets for Platform ( pc ):
- filea.txt
- fileb.txt
- filec.txt
- filee.cfg
- filef.cfg
- do-not-add-me.txt
Total number of assets for Platform ( pc ): 6.
```

The `.seed` and `.assetlist` files you need now exist, so you can begin the comparison operations and put together a final bundle asset list.

**Note**

From here, picking either of the next two steps will finish the tutorial. To run each comparison command on its own, follow the steps in section 1.6.4. To run all the comparison operations in a single command, follow the steps in section 1.6.5.


Prerequisites: [owning section or bus context](asset-list-delta-comparison-operation.md).
