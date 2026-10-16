# Adding and Connecting Nodes

<a id="source-adding-and-connecting-nodes"></a> <a id="source-adding-and-connecting-nodes-1"></a> <a id="source-creating-a-chain-of-linked-nodes"></a> <a id="source-spawning-a-connected-node-off-an-existing-nodes-output-pin"></a> <a id="source-dropping-a-node-into-the-link-between-two-wired-nodes"></a> <a id="source-wiring-two-existing-nodes-together-on-their-own"></a>

The simplest route is to drag a node out of the **Node Palette** and drop it on the canvas. There are also faster ways to drop in and wire up nodes that bypass the **Node Palette** entirely, covered in the sections that follow.

### Creating a Chain of Linked Nodes

Daisy chaining lets you stamp out nodes one after another, with Script Canvas wiring each new node's pins back to the node before it on your behalf.

**To create a chain of linked nodes**

1. Toward the right edge of the graph, press **Shift** + **Right-click**.

1. Type the full or partial name of the node you're after into the context menu's search box.

1. Either press **Enter** to take the highlighted result or click a different node name from the list.

The new node lands on the graph with a connector trailing out of its output pin, and the context menu reopens on its own so you can drop in and link the next node.

1. Keep adding linked nodes for as long as you like; the ones you placed earlier slide off toward the left as you go.
**Note**
Begin a chain on the left of the graph and the nodes you produce will rapidly disappear off-screen. So that earlier nodes stay visible, kick things off with **Shift+Right-click** over on the right side of the graph.

1. Press **ESC** when you want to leave daisy-chaining mode.

### Spawning a Connected Node Off an Existing Node's Output Pin

**To branch a fresh, wired-up node off one node's output pin**

1. Starting at an output pin on the existing node, pull a line out onto the canvas.

1. Type the full or partial name of the node you're after into the context menu's search box.

1. Either press **Enter** to take the highlighted result or click a different node name from the list. The pins of the new node wire themselves up to the existing node's pins automatically.

1. Want a whole chain off that output pin? Hold **Shift** while you pull a line out of the output pin and onto the canvas.

### Dropping a Node Into the Link Between Two Wired Nodes

When you place a node on top of a live connection, it can hook itself up on its own; there are two routes to that:
+ Slide an existing node into the gap.
+ Spawn a brand-new node in the gap.

**To splice an already-existing node into the link between two wired nodes**

1. Drag a node onto the line joining the two nodes and hold it there.

1. The moment an expanding, box-shaped animation plays, the pins are linked; Script Canvas shoves the neighboring nodes out of the way to make room.

1. Node nudging ships turned on. To toggle it, go to **Edit**, **Settings**, **Global Preferences** and check or uncheck the **Allow Node Nudging On Splice** option.

**To spawn a brand-new node onto the link joining two wired nodes**

1. Right-click the line joining the two nodes.

1. Within the context menu's search box, do either of the following:
   + Type the node's name and press **Enter**.
   + Pick a node out of the list.

The new node's pins hook up automatically to the node on its left and the one on its right.

### Wiring Two Existing Nodes Together on Their Own

Drop one node directly over another, and the matching pins get paired up for you by Script Canvas.

**To have two nodes link up by themselves**

1. Drag a node onto the edge of the node you mean to join it to, pausing there a moment. As an example, bring the left edge of one node over the right edge of the other.

1. Once the expanding, box-shaped animation plays across the overlapping nodes, their pins are connected.

1. Reposition the new node on the graph however you like.
