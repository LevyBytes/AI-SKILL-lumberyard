# Script Canvas Tutorial

<a id="source-step-5-create-a-script-to-move-your-sphere"></a> <a id="source-step-6-add-movement-on-the-x-axis-for-your-sphere"></a>

Having gotten your first script working, you can wire up nodes that move the sphere. You'll also scale the input event value to govern how fast it moves.

**To move your sphere**

1. In the **Script Canvas** editor, in the **Node Palette**, type **multiply** into the search box.

1. Under **Math**, drag **Multiply** out of the **Node Palette** onto the graph.

1. Wire the **Held** pin of **Input Handler** into the **In** pin of the **Multiply** node. This connection runs the **Multiply** node after the input handler receives a held event.

1. Wire the **Value** pin of **Input Handler** into the **Value A** pin of the **Multiply** node.

1. On the **Multiply** node, put **0.1** in **Value B**. Scaling the input event down this way slows the movement.

1. In the **Node Palette**, type **move** into the search box.

1. Under **Entity**, **Transform**, drag **Move Entity** out of the **Node Palette** onto the graph.

1. In the **Node Palette**, type **create from values** into the search box.

1. Under **Math**, **Vector3**, drag **Create From Values** out of the **Node Palette** onto the graph. This node assembles a vector 3 out of a number.

1. Wire the **Out** pin of **Multiply** into the **In** pin of the **Create From Values** node.

1. Wire the **Result** pin of **Multiply** into the **Y** pin of the **Create From Values** node. Since only a y direction is needed, leave **X** and **Z** at their default (`0`).

1. Wire the **Out** pin of **Create From Values** into the **In** pin of the **Move Entity** node.

1. Wire the **Vector 3** pin of **Create From Values** into the **Direction** pin of the **Move Entity** node.

1. Confirm your `player.scriptcanvas` graph matches what's shown below.

1. Save your graph.

1. In Lumberyard Editor, press **Ctrl+G** to switch into game mode and try out your script.

1. Press **W** to drive the sphere forward and **S** to drive it backward.

1. Once you've finished testing, press **Esc**.

### Step 6: Add Movement on the X-Axis for Your Sphere

Having turned your input event value into y-axis motion for the entity, you can now extend it to the x-axis.

**To add movement on the x-axis**

1. In the **Script Canvas** editor, drag across the graph to grab the **Input Handler**, **Multiply**, **Create From Values**, and **Move Entity** nodes. The selected nodes get an orange outline.

1. Press **Ctrl+C** to copy them.

1. Press **Ctrl+V** to paste the copies along with their connections. This duplicates the existing script so you can adjust the copy for x-axis motion.

1. With them still selected, move the nodes clear of the originals.

1. On the duplicate **Input Handler** node, set **Event Name** to **move_x**.
**Example**

Your `player.scriptcanvas` graph should resemble the following.

1. On the duplicate **Multiply** node, shift the connection from the **Y** pin over to the **X** pin on the duplicate **Create From Values** node.
**Note**
Disconnect a connection by dragging it onto empty canvas. Delete one by holding **Alt** and clicking it.

1. Confirm your `player.scriptcanvas` file graph matches what's shown below.
**Example**

1. Save your graph.

1. In Lumberyard Editor, press **Ctrl+G** to switch into game mode and try out your script.

1. Do the following:

1. Press **W** to drive the sphere forward.

1. Press **S** to drive the sphere backward.

1. Press **A** and **D** to slide the sphere sideways.

1. Once you've finished testing, press **Esc**.


Prerequisites: [owning section or bus context](prerequisites.md).
