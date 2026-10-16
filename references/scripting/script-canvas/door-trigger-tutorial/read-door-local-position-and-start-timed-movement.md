# Script Canvas Tutorial: Opening and Closing a Door with Trigger Areas and Variables: Read door-local position and start timed movement



1. Grab the **Door Mesh** entity's position and interpolate toward the destination as follows:

1. In the **Node Palette**, type **get local** into the search box.

1. Under **Entity**, **Transform**, drag **Get Local Translation** onto the canvas. With this node you read the **Door Mesh** entity's present position and interpolate to the destination. A local translation is the entity's translation measured relative to its parent.

1. On the **Get Local Translation** node, hover over the **Source** text box and click the target button. Once active, the target button shows an orange outline.

1. In the **Entity Outliner**, pick **Door Mesh** to set the **Door Mesh** entity as the **Source** property on the **Get Local Translation** node.
**Note**
To clear an entity reference, right-click the **Source** text box twice and choose **Set to Self**.

1. In the **Script Canvas** editor, from both **Set destination_position** nodes, drag the **Out** pins into the **In** pin of **Get Local Translation**.
**Note**
With several connections feeding one logic pin, the node runs once for each triggered execution. It even runs more than once within the same game tick if multiple executions trigger together.

1. Run nodes for a set number of seconds as follows:

1. In the **Variable Manager**, drag **current_position** onto the canvas and click **Set current_position**.

1. Wire the **Out** pin of **Get Local Translation** into the **In** pin of the **Set current_position** node.

1. Wire the **Translation** pin of **Get Local Translation** into the **Vector3** pin of the **Set current_position** node.

1. In the **Node Palette**, type **duration** into the search box, then under **Timing**, drag **Duration** onto the canvas.

1. Wire the **Out** pin of **Set current_position** into the **Start** pin of the **Duration** node. Firing the **Duration** node resets its timer.

1. On the **Duration** node, put **1.0** (seconds) in **Duration**.
**Example**

1. Set up interpolation between the current position and the destination as follows:

1. In the **Variable Manager**, drag **current_position** onto the canvas, then click **Get current_position**.

1. In the **Variable Manager**, drag **destination_position** onto the canvas, then click **Get destination_position**.

1. In the **Node Palette**, type **lerp** into the search box, then under **Math**, **Vector3**, drag **Lerp** out of the **Node Palette** onto the canvas. This node mixes two values according to its **Percentage** property.

1. Wire the **Out** pin of **Duration** into the **In** pin of the **Get current_position** node.

1. Wire the **Elapsed** pin of **Duration** into the **Percentage** pin of the **Lerp** node.

1. Wire the **Out** pin of **Get current_position** into the **In** pin of the **Get destination_position** node.

1. Wire the **Vector3** pin of **Get current_position** into the **Start** pin of the **Lerp** node.

1. Wire the **Out** pin of **Get destination_position** into the **In** pin of the **Lerp** node.

1. Wire the **Vector3** pin of **Get destination_position** into the **End** pin of the **Lerp** node.
**Example**

1. Position the door while the **Duration** node blends between the current and destination spots, as follows:

1. In the **Node Palette**, type **set local translation** into the search box, then under **Entity**, **Transform**, drag **Set Local Translation** onto the canvas.

1. Wire the **Out** pin of **Lerp** into the **In** pin of the **Set Local Translation** node.

1. Wire the **Vector3** pin of **Lerp** into the **Translation** pin of the **Set Local Translation** node.

1. On the **Set Local Translation** node, hover over the **Source** text box and click the target button.

1. In the **Entity Outliner**, pick **Door Mesh** to set the **Door Mesh** entity as the **Source** property on the **Set Local Translation** node.

1. Confirm your `door.scriptcanvas` graph matches what's shown below.
**Example**

1. Save your graph.

1. In Lumberyard Editor, press **Ctrl+G** to switch into game mode and try out your script.

1. To roll the sphere forward into the door trigger area and slide the door open, press the **W**, **A**, **D** keys.

1. To roll the sphere back out of the trigger area and slide the door shut, press **S**.

1. Once you've finished testing, press **Esc**.


Prerequisites: [owning section or bus context](prerequisites.md), [complete section setup and conditions](create-a-script-to-open-and-close-the-door.md).
