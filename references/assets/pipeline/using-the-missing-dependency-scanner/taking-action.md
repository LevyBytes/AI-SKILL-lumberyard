# Using the Missing Dependency Scanner: Using the Missing Dependency Scanner, Taking Action

<a id="source-using-the-missing-dependency-scanner"></a> <a id="source-using-the-missing-dependency-scanner-1"></a> <a id="source-taking-action"></a>

Point the `AssetProcessorBatch.exe` tool at your files to scan them for patterns that resemble missing dependencies. To run a scan, invoke the `AssetProcessorBatch.exe` command with the `dependencyScanPattern` (or `dsp`) flag. Since the command runs a SQL query under the hood, write your search strings in SQL-compatible syntax — for instance, the wildcard character is `%`, not `*`.

The following command scans every file carrying the `.txt` extension.

```
AssetProcessorBatch.exe /dependencyScanPattern=%.txt 
```

What the command scans is the **ProductName** column of the **Products** table in the asset database. Working across several passes, the scanner narrows things down so it presents only the results that are likely to be missing dependencies. It hunts for patterns — paths, asset IDs, UUIDs — that map to products already present in your game. Whatever the scan turns up gets stored in the **MissingProductDependencies** table of the asset database.

### Taking Action

When a scan of your project's assets returns results, check each one to confirm it's a real dependency.
+ Where the results are false positives, mark the files with the asset tagging system so future scans skip them safely. Files tagged `editoronly` or `shader` in the file `exclude.filetag` get passed over by the scanner. For more information about file tagging, see [Using the File Tagging System to Include or Exclude Assets](../using-the-file-tagging-system-to-include-or-exclude-assets.md).
+ Where the reported dependencies really are missing, revise the builder for that asset so it emits the dependency. For more information, see the [Declare Product Dependencies](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md#asset-builder-custom-create-builder-class-optional-declare-product-dependencies) section of the [Creating a Custom Asset Builder](../creating-a-custom-asset-builder/builder-resources.md) page.
