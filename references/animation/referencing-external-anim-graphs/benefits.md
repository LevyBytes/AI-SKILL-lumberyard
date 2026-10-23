# Referencing External Anim Graphs

<a id="source-referencing-external-anim-graphs-using-debug-mode-to-refine-the-simulation-working-with-camera-screen-effects-using-cvars-to-configure-terrain-and-cascade-shadow-maps"></a> <a id="source-overview"></a> <a id="source-referencing-external-anim-graphs"></a> <a id="source-referencing-external-anim-graphs-1"></a> <a id="source-benefits"></a> <a id="source-using-external-anim-graphs"></a>

Wrangling a node-based animation system that runs to thousands of nodes is no small task. Although the hierarchical nodes in Lumberyard's **EMotion FX Animation Editor** ease some of that burden, sweeping changes to game logic across the board remain tricky.

From Lumberyard version 1.18 onward, **Animation Editor** reference nodes let you point at external animation graph (anim graph) files. Doing so trims the size and intricacy of anim graphs and cuts down on mistakes. A reference node acts as the root state machine of whatever anim graph it points to and always produces a single pose.

**Topics**
+ [Benefits](benefits.md)
+ [Using External Anim Graphs](benefits.md)
+ [Best Practices for Using Referenced Anim Graphs](best-practices-for-using-referenced-anim-graphs.md)

### Benefits

Referencing anim graphs pays off in several ways:
+ **Sharing anim graph pieces or snippets**– You can craft reusable anim graph pieces or snippets and drop them into any number of other anim graphs. You might, say, assemble a single locomotion anim graph segment that every character shares while keeping the rest unique. Referencing spares you from copying and pasting that same anim graph at each point of use.
+ **Ease of maintenance** – A shared anim graph lives in just one location for upkeep. Copied-and-pasted anim graphs, by contrast, each demand separate maintenance.
**Note**
Since altering a referenced anim graph can disrupt how another behaves, staying on top of your referencing hierarchy matters. For more information, see [Best Practices for Using Referenced Anim Graphs](best-practices-for-using-referenced-anim-graphs.md).
+ **Greater ease of collaboration** – Keeping anim graphs cleanly separated lets several people author animation for different characters at the same time.

### Using External Anim Graphs

Here you'll learn to add reference nodes inside the **Animation Editor**, hook external anim graphs up to them, and then view and manage the graphs you've referenced.

**To create a reference to an external anim graph**

1. In the **Animation Editor**, do one of the following:
   + From the **Anim Graph** grid, right-click and pick **Create Node**, **Sources**, **Reference**.
Illustration: Create a reference node from the Anim Graph grid. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).
   + Open the **Anim Graph Palette** tab, then drag the **Reference** node out of **Sources** and drop it onto the grid.
Illustration: Drag a reference node from the Anim Graph Palette to the Anim Graph grid. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).

Once added, the new reference node shows up purple within the **Anim Graph** grid.
Illustration: A new reference node in the Anim Graph grid. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).

1. Click the **Reference** node to select it; selecting it turns the node orange.
Illustration: Click a reference node to see its attributes. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).

Within the **Attributes** tab, the **Reference** section lists this reference node's attributes.

| Attribute | Description |
| --- | --- |
| **Name** | The reference node's name. |
| **Anim graph** | The anim graph the node references. With none set, the node outputs the actor's bind pose. |
| **Motion set asset** | The motion set the referenced anim graph plays from. Left empty, the referenced graph uses the motion set of the graph that holds the reference node. Setting an asset adds an **Active motion set** entry that picks one motion set inside that asset; the asset's root motion set is picked by default. |
| **Parameter mask** | The anim graph parameters that appear as input ports on the reference node. When a graph is assigned, the **Animation Editor** pairs parameters by name and type: paired parameters get no input port, while unpaired ones join the mask, become node inputs and start at their default values. Edit the mask to choose the input ports; parameters outside it are paired automatically, and an automatically paired parameter can still be added to the mask and set by hand. That matters when both graphs share a parameter name with different ranges: a leader graph's `Speed` may run over `[0.0, 1.0]` while another team's locomotion graph expects `Speed` over `[0.0, 100.0]`, so remap the leader's `Speed` to the referenced graph's range, feeding the value through a visual connection. |

1. Over on the **Attributes** tab, next to **Anim graph**, click the (**...**) icon.
Illustration: Click to browse to an external anim graph for the reference node. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).

1. When the **Pick EMotion FX Anim Graph** dialog box opens, choose the `.animgraph` file to bind to the reference node and click **OK**.
Illustration: Choose the anim graph to assign to the reference node. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).

1. Back in the **Anim Graph** grid, double-click that reference node to reveal the nodes held inside the referenced anim graph.
Illustration: Double-click the Reference node. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).

1. Keep double-clicking to descend through the nested nodes. Here, for instance, the referenced anim graph holds a **StateMachine** node, and that **StateMachine** node in turn holds an **EntryNode** and an **ExitNode**.
Illustration: Double-click the next node. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).

Viewed this way, a referenced anim graph is read-only.
Illustration: Referenced anim graphs in the Animation Editor are read-only. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).

1. Where you currently sit in the node hierarchy is shown along the top of the grid. Click any node name there to jump back to an earlier node.
Illustration: Click a node name to see the node in the Anim Graph grid. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).

1. At the **Anim Graph** grid's upper right, click the navigation page icon.
Illustration: Click the Toggle Navigation Pane icon. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).

The navigation pane slides open along the grid's right edge and lays out the node hierarchy. Every loaded anim graph appears in this pane. The current node's name is shown in bold. Each node's color signals its type — entry nodes show green, exit nodes show red, for example.
Illustration: The navigation pane showing the node hierarchy ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).

1. To make edits to an external anim graph, right-click the reference node it's bound to and pick **Open '***filename***.animgraph' file**. Edits you make there propagate to every anim graph that references it.
Illustration: Right-clicking a reference node to edit the anim graph that is assigned to it. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/referencing-character-animation-editor-anim-graph.md)).
