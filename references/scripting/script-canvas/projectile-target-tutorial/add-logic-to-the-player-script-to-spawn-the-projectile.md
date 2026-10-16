# Script Canvas Tutorial

<a id="source-step-6-add-logic-to-the-player-script-to-spawn-the-projectile"></a>

With the input binding ready, extend the **Player** script so a press of the **Spacebar** spawns the projectile.

**To add logic to the player script**

1. In Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. From the **Script Canvas** editor, choose **File**, **Open**. Pick `player.scriptcanvas`, then click **Open**.

1. Set up the event node to watch for the input event:

1. In the **Node Palette**, type **input** into the search box.

1. Under **Gameplay**, **Input**, drag **Input Handler** out of the **Node Palette** onto the graph. **Input Handler** is an event node: when an event fires, it relays a message into the script.

1. Set **Event Name** to **shoot**.

1. Control how fast the shoot event repeats:

1. In the **Node Palette**, type **once** into the search box.

1. Under **Logic**, drag **Once** out of the **Node Palette** onto the graph.

1. Wire the **Held** pin of **Input Handler** into the **In** pin of the **Once** node.

1. In the **Node Palette**, type **spawn** into the search box.

1. Under **Gameplay**, **Spawner**, drag **Spawn** out of the **Node Palette** onto the graph.

1. Wire the **Out** pin of **Once** into the **In** pin of the **Spawn** node.

1. On the **Spawn** node, for **Source**, type the name of the child entity carrying the **Spawner** component from [Step 4](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-tutorial-collisions-targets.md#script-canvas-tutorial-collisions-targets-step-four).

1. In the **Node Palette**, type **delay** into the search box.

1. Under **Timing**, drag **Delay** out of the **Node Palette** onto the graph.

1. Wire the **Out** pin of **Spawn** into the **In** pin of the **Delay** node.

1. On the **Delay** node, put **0.25** (seconds) in **Time**.

1. Wire the **Out** pin of **Delay** into the **Reset** pin of the **Once** node.
**Note**
Execution on a node always runs left to right. See [Inputs, Outputs, and Connection Types](../understanding-script-canvas-nodes/inputs-outputs-and-connection-types.md) for more.

1. Confirm your `player.scriptcanvas` graph matches what's shown below.
**Example**

1. Choose **File**, **Save**, or just press **Ctrl+S**.

1. In Lumberyard Editor, press **Ctrl+G** to switch into game mode and try out your script.

1. Do the following:
   + Press **W** to drive the sphere forward.
   + Press **S** to drive the sphere backward.
   + Press **A** and **D** to slide the sphere sideways.
   + Press the **Spacebar** to launch a projectile straight ahead.

Holding the **Spacebar** fires the spawn just once, and every 0.25 seconds the **Delay** node resets the **Once** node.

1. Once you've finished testing, press **Esc**.


Prerequisites: [owning section or bus context](prerequisites.md).
