# Script Canvas Debugging: Examining Captured Data, Debugging a Dynamically Spawned Graph, In-Game Debugging, Notes, Performance, Saving Issues

<a id="source-examining-captured-data"></a> <a id="source-debugging-a-dynamically-spawned-graph"></a> <a id="source-in-game-debugging"></a> <a id="source-notes"></a> <a id="source-performance"></a> <a id="source-saving-issues"></a>

What you capture lands in a log ordered by processing sequence, with each line standing for one node's processing.

Illustration: Captured data in the Script Canvas debugger. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).

**Note**
At present, only one set of captured data can be held at a time. Capturing a fresh set wipes out the previous one.

**To examine the captured data**

1. Click a line in the log to bring up the matching Script Canvas node.

A line generally displays the node's **In** signal and **Out** signal. When the **In** or **Out** signal is missing, the node sits at either the start or the end of its execution line. In the image below, for instance, the **Set Location Rotation** node closes out the execution line, so it shows no **Out** signal.
Illustration: Choosing a debugger line to show the corresponding node on a Script Canvas graph. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).

1. Step through the log messages in the debugger panel with the up or down arrow keys; as you go, the matching node lights up in the Script Canvas graph.

1. Expand a log message to inspect the data the node was working with.
Illustration: Expanding a log message to reveal its data. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).
**Note**
A few nodes tack on extra information that shows up as annotations. The **Print** node, for example, sends along the full string it displayed.

1. Click the Illustration: Expand log messages. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)). expand icon to open every line.

1. Click the collapse Illustration: Expand log messages. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)). icon to close every line.

1. Use the **Search** box to look up a node by name (or several names).
Illustration: Using search to find specific nodes in the Script Canvas debugger. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).

### Debugging a Dynamically Spawned Graph

A dynamically spawned graph is typically bound up in a dynamic slice. Since the engine can't know such graphs at edit time, picking them out has to happen by graph name instead of by whatever entity or entities carry them.

**To debug a dynamically spawned graph**

1. On the **Graphs** tab, pick the graph's name.

1. From there, follow the same steps you'd use for any other Script Canvas graph. The debugger logs the graph's operations once it goes active during gameplay.

### In-Game Debugging

For in-game debugging, point the Script Canvas debugger at a running game launcher.

**To debug a running game**

1. Run `GridHub.exe` out of the `Bin64vcxxx` directory matching your Visual Studio version (for example, `lumberyard_version\dev\Bin64vc141\GridHub.exe`). GridHub supplies the network environment that links Lumberyard with its tools. For more, see [Using GridHub](../../../networking/using-grid-hub/registering-an-application-in-grid-hub.md).
**Note**
GridHub has to be running before any non-editor targets will show up on the **Live** tab.

1. Launch your game's launcher (for example, `lumberyard_version\dev\Bin64vc141\SamplesProjectLauncher.exe`.

1. On the Script Canvas debugger's **Live** tab, pick the launcher from the list of debug targets. Choosing the launcher as the target records Script Canvas execution for whichever graphs you specify.
Illustration: Choosing a launcher debug target. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).

### Notes

Bear the following in mind whenever you use the Script Canvas debugger.

### Performance

While it's capturing data, the editor slows down badly. Counter this by switching off live updates and steering clear of long capture sessions. Long sessions can quickly send logging events soaring. Picture a game at 60fps with 40 Script Canvas nodes firing every tick: that's 2400 log messages to display each second, which climbs to 144,000 messages after a single minute. Keeping the scope and intensity of logging in check is the way to hold the captured volume down.

### Saving Issues

Modify a graph and save it, and some IDs get remapped inside the asset though not inside the visualized Script Canvas scene. The upshot is that the unified ID used in logging messages stops matching the visual presentation, which breaks the visual scraping. The fix is to close the Script Canvas scene and reopen it.


Prerequisites: [owning section or bus context](choosing-entities-and-graphs-to-debug.md).
