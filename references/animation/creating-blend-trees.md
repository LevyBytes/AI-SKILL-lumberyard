# Creating Blend Trees: Creating Blend Trees

<a id="source-creating-blend-trees"></a> <a id="source-creating-blend-trees-1"></a>

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

Within the **Animation Editor**, an animation graph is built from nodes and connections that lay out transitions along with the way data moves between nodes. Both state machines and blend trees are supported by the **Animation Editor**. For more information about state machines, see [About State Machines](animation-editor-concepts-and-terms/adding-parameters-to-an-animation-graph.md).

Picture a blend tree as a left-to-right run of nodes whose input and output ports are color coded by data type. A node's input ports sit on its left side, its output ports on the right. Whatever pose is wired to the **Final Node** is what the blend tree emits; that node ships with every blend tree and can't be deleted. Choose not to wire a node to **Input Pose**, and the **Final Node** falls back to a bind pose.

**To create a blend tree**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, on the **Anim Graph** tab, click the **+** icon to make an animation graph.

1. Click the **Save** icon. Browse to the directory where you'd like your animation graph saved. Type a name for your file and then click **Save**.

1. In the center pane, on the **Anim Graph** tab, right-click the grid, then pick **Create Node**, **Sources**, **Blend Tree**.

As an alternative, from the **Anim Graph Palette**, on the **Sources** tab, drag **Blend Tree** onto the animation graph.

1. Open the blend tree node you just made by double-clicking it. Doing so adds a new link above the animation graph carrying the node name. The **Final Node** turns up as well.

1. Work through the following to add nodes and connections:

1. In the animation graph, right-click the grid and pick **Create Node**. Pick a node from these categories:
      + **Sources**
      + **Blending**
      + **Controllers**
      + **Logic**
      + **Math**
      + **Misc**

1. Do step 6a again to drop more nodes into your blend tree.

1. Wire the nodes by dragging inputs onto outputs. Watch for these color cues:
      + Gray – Dashed gray helper lines flag the ports you're allowed to connect to.
      + Green – When releasing the mouse button is okay, the connection curve goes green.
      + Red – When the connection isn't allowed, the connection curve goes red.
      + Yellow – In transition states the connection curve goes yellow, such as while you drag a connection between ports.

**Topics**
+ Creating and Visualizing Blend Spaces
+ Blending Poses with Blend Nodes
