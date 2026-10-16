# Converting Slices with the Slice Upgrade Pipeline

<a id="source-warnings-in-the-slice-builder-settings-file"></a> <a id="source-slice-dependency"></a> <a id="source-read-only-files"></a> <a id="source-renaming-the-source-slice-file"></a>

For the Slice Upgrade Pipeline to run, the settings file `SliceBuilderSettings.json` must sit in the `lumberyard_version\dev` folder. By default the file holds:

```
{
    "EnableSliceConversion": false
}
```

When something is wrong with this file, the Asset Processor log may surface one of these warnings:
+ `Error in Slice Builder Settings File. Using Default Slice Builder Settings.`
+ `Failed to Load Slice Builder Settings File. Using Default Slice Builder Settings.`
+ `Slice Builder Settings File Missing. Using Default Slice Builder Settings.`
+ `Loading Slice Builder Settings Failed. Using Default Slice Builder Settings.`

Confirm that the settings file is in the right spot, is not open in some other application, and holds the json content shown above.

### Slice Dependency

When a nested slice has missing dependencies, the upgrade fails because the slice could not be instantiated. Fix the dependency issue to let the upgrade proceed.

```
Failed to Upgrade Slice: SlicePath - Slice Instantiation Failed.
```

### Read-Only Files

Any slice flagged read-only fails to process and produces this log output:

```
This slice file is out of date: SlicePath
To Enabled Automatic Upgrades:
Make sure the slice isn't marked Read-Only. If using Perforce, check out the slice file.
```

### Renaming the source slice file

If, for whatever reason, the source slice file cannot be renamed during the upgrade, the Asset Processor log may show one of these errors:
+ `Failed to Upgrade Slice: SlicePath - Could not rename existing file`
+ `Failed to Upgrade Slice: SlicePath - Could not rename new slice temp file`
+ `Failed to Upgrade Slice: SlicePath - Could not open replacement slice file for writing`
+ `Failed to Upgrade Slice: SlicePath - Could not write replacement slice file`

Should any of these appear, confirm that no other application has the slice file open and that writing the file into the directory holding the source slice is permitted.


Prerequisites: [owning section or bus context](when-do-i-use-the-slice-upgrade-pipeline.md).
