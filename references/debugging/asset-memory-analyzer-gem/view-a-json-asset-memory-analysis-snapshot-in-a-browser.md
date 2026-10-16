# Asset Memory Analyzer Gem: View a JSON Asset Memory Analysis Snapshot in a Browser

<a id="source-view-a-json-asset-memory-analysis-snapshot-in-a-browser"></a>

A web viewer bundled with Lumberyard lets you open `JSON` snapshots in a browser. You'll find it at `\dev\Gems\``AssetMemoryAnalyzer/www/AssetMemoryViewer/index.html`. Open `index.html`, then either drag-and-drop the `JSON` file onto the page or click the target area to browse for it. The file's contents then turn up in an expandable table.

**Note**
Chromium based browsers are most reliable.

Any column can serve as the table's sort key. The columns break the data down along several axes:
+ **Heap** allocations and **VRAM** allocations
+ **Local** summary not including any sub-assets and **Total** summary including all sub-assets
+ **Number** of allocations and **Kilobytes** allocated

Expand an asset and you'll get its individual allocations plus the sub-assets pulled in through references.

The fields atop the table let you narrow the assets by their label across a range of conditions, regular expressions among them.


Prerequisites: [owning Asset Memory Analyzer Gem context](enable-the-asset-memory-analyzer.md).
