# Enabling Asset Processor's Faster Scanning Mode: Enabling Asset Processor's Faster Scanning Mode, Performing a Full Scan

<a id="source-enabling-asset-processors-faster-scanning-mode"></a> <a id="source-enabling-asset-processors-faster-scanning-mode-1"></a> <a id="source-performing-a-full-scan"></a>

Asset Processor's **Faster Scanning Mode** trims Lumberyard's startup scan by skipping the check for cache changes that happened while Asset Processor was shut down. That can save you time whenever a project has plenty of assets to process.

**Faster Scanning Mode** is on out of the box. You can flip it on or off at any moment without restarting the Asset Processor, even mid-scan, and Asset Processor keeps your choice from one session to the next.

**To disable Faster Scanning Mode**

1. Open [Asset Processor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-processor.md).

1. Choose **Tools** and clear **Faster Scanning Mode**.

**To perform a full scan**
+ Click **Start Scan**. That kicks off a full scan right away, hunting for files absent from the cache and rebuilding the source files that need it.

The batch version of Asset Processor also takes a command line switch for **Faster Scanning Mode**.

```
AssetProcessorBatch.exe --zeroAnalysisMode
```

With the feature turned on, you can also rely on console-mode `stdout` or open GUI log windows that show how well **Faster Scanning Mode** is doing. The output message reports how many files needed full analysis out of the total file count.

**Example**

```
~~Debug~~5303 files reported from scanner.  2903 unchanged files skipped, 2400 files processed
```

For more information, see [Configuring the Asset Pipeline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-configuring.md).

### Performing a Full Scan

Choose a full scan and Asset Processor carries out the steps below. The low-cost ones each eat up under 1% of the total time.
+ (Low) Works out which builders own the job of building a given file, inspecting the builder patterns (like `*.tif` or `*.fbx`) registered at startup.
+ (Low) Pulls the file's record from the database to recall how it fared on the prior pass.
+ (Low) Sets the freshly computed job fingerprints against the jobs emitted before to spot any change.
+ (Moderate) Produces a job fingerprint folding in the modtimes of source files and their dependencies plus the versions of the builders in play.
+ (High) Walks the cache directory to confirm that each product emitted for this source file last time is still there.
+ (Very high) Hands the file off to its registered builders so they can queue up jobs.

When everything in the list below holds for a source file turned up by the scan, that file can be left out of reanalysis.
+ On disk, the source file is unchanged, carrying the same modtime it had before.
+ On disk, the files this source depends on are likewise unchanged, with their earlier modtimes intact.
+ Last time around, the builders tied to this source file finished it cleanly, with no failures or errors.
+ The builders tied to this source file picked up neither a new version nor a new analysis fingerprint.
+ No newly added builders are eligible to act on this source file.
+ No builder that once could have handled this source file has since been taken out of the enabled set.
+ No builder has altered which source files it covers.

Asset Processor opens the scan with a check made up of the following steps, every one of them cheap.
+ (Very low) Gathers modtime data for each file it scans as Asset Processor starts up.
+ (Very low) Determines, by comparing against prior data, whether the source file at hand saw any builder version change or analysis-fingerprint change.
+ (Very low) Sets the file's modtime against the time recorded for it earlier in the database.
+ (Low) Reads the database files table for a roster of every file and its modtime from past runs.
+ (Low) Reads the database sources table for a roster of every source asset and its builder-fingerprint signature.

If any one of these checks comes back false, that source flows through the normal, unaltered analysis pipeline. Put differently, **Faster Scanning Mode** changes nothing about the analysis itself.
