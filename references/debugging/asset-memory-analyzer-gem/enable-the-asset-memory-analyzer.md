# Asset Memory Analyzer Gem

<a id="source-asset-memory-analyzer-gem"></a> <a id="source-asset-memory-analyzer-gem-1"></a> <a id="source-enable-the-asset-memory-analyzer"></a> <a id="source-view-live-asset-memory-analysis-with-imgui"></a> <a id="source-export-an-asset-memory-analysis-snapshot-to-a-file"></a>

Keeping resources under control is critical, above all on platforms such as mobile devices and consoles, where both heap (system memory) and video memory (VRAM) run scarce. Across any given project, the bulk of the memory it gets to run with goes to the asset files that make it up — models, textures, animations, and audio. **Asset Memory Analyzer** reveals how memory gets spread across your assets while the project runs. For balancing memory use and wringing the best performance out of a project, it's a tool you won't want to be without.

The **Asset Memory Analyzer** is an Amazon Lumberyard Gem that lays out a per-asset table of heap and VRAM allocations by way of the **ImGUI** (Immediate Mode Graphical User Interface) overlay. On top of showing live allocations for the assets loaded in the project, the **Asset Memory Analyzer** can write allocation data out to `JSON` and `CSV` files.
+ [Enable the **Asset Memory Analyzer**](enable-the-asset-memory-analyzer.md)
+ [View Live Asset Memory Analysis with **ImGUI**](enable-the-asset-memory-analyzer.md)
+ [Export an Asset Memory Analysis Snapshot to a File](enable-the-asset-memory-analyzer.md)
+ [View a JSON Asset Memory Analysis Snapshot in a Browser](view-a-json-asset-memory-analysis-snapshot-in-a-browser.md)
+ [Instrumenting Code for Asset Memory Analysis](instrumenting-code-for-asset-memory-analysis.md)

### Enable the **Asset Memory Analyzer**

Putting the **Asset Memory Analyzer** to work means switching on asset scope tracking, configuring and compiling a **profile** build of your project, and turning on asset memory analysis.

1. Through Project Configurator, add the **Asset Memory Analyzer** Gem and ImGUI Gem to your project.

1. Switch on asset scope tracking by uncommenting the `enable_memory_tracking` line and setting it to `True` in the `user_settings.options` file found under `\dev\_WAF_\`.

```
   ...
   ;use_crcfix = True
   enable_memory_tracking = True
   ;generate_sig_debug_output = False
   ...
```

1. Configure your project.

**lmbr_waf configure**

1. Build a **profile** build of your project.

**lmbr_waf build_*win_x64_vs2019*_profile -p all --progress**

1. Enable asset memory analysis by setting the CVAR `assetmem_enabled=1` from the Editor Console. To keep the setting around, add `assetmem_enabled=1` to a fitting config file such as `/dev/system_windows_pc.cfg`.

### View Live Asset Memory Analysis with **ImGUI**

For a live look at asset memory allocation, turn on the **ImGUI** overlay during gameplay and pick **Asset Memory Analyzer** in the **ImGUI** window.

1. In the Lumberyard Editor, hit Ctrl+G or click the **Play** button to run your project.

1. Press the Home key to bring up the ImGUI overlay window.

1. From the top of the **ImGUI** overlay window, choose **Asset Memory Analyzer**.

Every recorded asset shows up alongside its allocation count and total size in kilobytes, split between heap and VRAM. The controls running along the top of the **ImGUI** overlay window let you sort the table by heap size, heap count, VRAM size, VRAM count, or alphabetically by asset label.

**Note**
An asset's label is its full path starting from the root of the project folder.

Click the **arrow** to an asset's left to unfold it and see the individual allocations and references that asset holds.

### Export an Asset Memory Analysis Snapshot to a File

A snapshot of asset memory allocation can be written out to a `JSON` or `CSV` file in three ways:
+ Click **Asset Memory Analyzer** in the **ImGUI** overlay window and pick **Export JSON** or **Export CSV**.
+ Run the console commands **assetmem_export_json** or **assetmem_export_csv** from the Editor Console to produce the file.
+ From C++, call `ExportJSONFile` or `ExportCSVFile` on the `AssetMemoryAnalyzerRequestBus`, passing `nullptr`, to write the file to its default spot.

```
  EBUS_EVENT(AssetMemoryAnalyzerRequestBus, ExportJSONFile, nullptr);
```

The snapshot file lands in the project log directory at `dev/Cache/ProjectName/pc/user/log`, named something like `assetmem-2020-01-30-11-45-25.json` or `.csv`.

**Note**
Given what the `CSV` format can carry, only a top-level overview of assets makes it into `CSV` — *minus* the nested drill-down you get from the `JSON` file or the **ImGUI** overlay window.
