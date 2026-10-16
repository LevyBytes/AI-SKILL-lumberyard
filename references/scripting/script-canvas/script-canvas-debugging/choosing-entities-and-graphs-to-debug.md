# Script Canvas Debugging: Script Canvas Debugging, Choosing Entities and Graphs to Debug, Configuring Debugger Options, Running the Debugger

<a id="source-script-canvas-debugging"></a> <a id="source-script-canvas-debugging-1"></a> <a id="source-choosing-entities-and-graphs-to-debug"></a> <a id="source-configuring-debugger-options"></a> <a id="source-running-the-debugger"></a>

You can debug a Script Canvas graph live while it runs in-game. Debug targets can be Lumberyard Editor itself or non-editor tools such as game launchers.

**To open the Script Canvas debugger and choose a target**

1. From the Script Canvas editor, choose **Tools**, **Debugging**. A debugger panel docks at the bottom of the Script Canvas editor.
Illustration: Choose Tools, Debugging. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).

1. On the debugging panel's **Live** tab, pick the debug target from the dropdown. Lumberyard Editor is the default, but you can instead point Script Canvas at the game running standalone. See [In-Game Debugging](examining-captured-data.md) for the details.
Illustration: Choosing the debug target. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).

### Choosing Entities and Graphs to Debug

With a debug target selected, your next move is to pick which entities and graphs to debug.

**To choose entities and graphs to debug**

1. Expand the items on the **Entities** tab to reveal entities whose Script Canvas graphs are open to debugging. The **Entities** tab lists the entities the debugger knows about at edit time that carry Script Canvas graphs.
Illustration: Entities with Script Canvas graphs. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).
**Note**
You can't run the same graph more than once on a single entity.

1. For a full roster of every Script Canvas graph in the project, click the **Graphs** tab. Each table row shows all the entities that use the graph in question. The **Graphs** tab comes in handy when you debug dynamically spawned scripts — more on that under [Debugging a Dynamically Spawned Graph](examining-captured-data.md) later in this topic.
Illustration: Graphs that are attached to entities. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).

1. From either the **Entities** tab or the **Graphs** tab, tick the check boxes beside the entities or graphs you intend to debug.
Illustration: Selecting entities to debug. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).

1. To grab every instance of a chosen graph, select **All Graph Instances**.
Illustration: Selecting all instances of a graph. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).

### Configuring Debugger Options

The options below let you shape how the debugger behaves.

**Auto Capture**

Illustration: The Auto Capture option enabled. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).

Turn this on when you want the debugger to start grabbing a target's output the instant it connects. With external tools, capture kicks off right away once enabled; with Lumberyard Editor, it begins as the editor enters game mode.

**Live Updates**

Illustration: The Live Updates option enabled. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).

Turn this on to watch the data arrive as it's captured. Leave it off and the capture happens quietly, with the data shown only after it completes.

**Note**
With live updates on and a heavy volume of data coming in, editor performance takes a clearly noticeable hit. Turning live updates off helps performance, particularly on longer captures.

### Running the Debugger

Once you've picked the entities or graphs to debug, you're set to run the Script Canvas debugger.

**To run the Script Canvas debugger**

1. Click **Capture**. Pressing **Capture** drops Lumberyard into gameplay mode on its own.
Illustration: The Script Canvas debugger Capture button. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).
**Note**
With **Editor** chosen as the capture target, the game has to be running before the debugger will return any results.

The Script Canvas debugger starts collecting data as the graph runs. With live updates on, the data shows up in the debugger panel the moment the graph under debug goes active during gameplay; otherwise it appears once the capture finishes.
Illustration: Data being captured in the Script Canvas debugger. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-debugging.md)).

1. When you've gathered enough, click **Capture** a second time to halt the data capture.
