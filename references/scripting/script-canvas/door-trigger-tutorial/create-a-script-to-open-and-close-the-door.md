# Script Canvas Tutorial: Opening and Closing a Door with Trigger Areas and Variables: Step 2: Create a Script to Open and Close the Door

<a id="source-step-2-create-a-script-to-open-and-close-the-door"></a>

With the door and trigger area in place, write a script that opens and shuts the door as another entity steps into or out of the trigger area.

**To create a script that opens and closes the door**

1. In the **Script Canvas** editor, open the `door.scriptcanvas` file.

1. In the **Node Palette**, type **trigger** into the search box, then under **Gameplay**, **Trigger Area**, drag **On Area Entered** onto the canvas.
**Note**
This event node makes it easy to tap into Lumberyard's EBus messaging system. For more, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

1. On the **Trigger Area** node, click **Add/Remove Events**, then select the **On Area Exited** check box. That surfaces the entered and exited events off the **Trigger Area** EBus.

1. In the bottom-right pane, within the **Variable Manager**, click **Create Variable**.
**Note**
Variable nodes let you hold and update persistent values across your graph. For more, see [Managing Script Canvas Variables](../managing-script-canvas-variables/adding-and-configuring-variables.md).

1. Choose **Vector3**, double-click **Variable 1**, and rename the variable to **opened_position**.

1. In the **Node Inspector**, set the **Z** value to **2**. A positive z-axis value lifts the door upward. Because the door entity is a child of **Door Group**, you can use local relative positions to define the door's open and closed spots.

1. Make another **Vector3** variable named **closed_position**. Leave its default of `0`, `0`, `0`.

1. Make another **Vector3** variable named **current_position**. Leave its default of `0`, `0`, `0`. This one tracks the door's current position.

1. Make another **Vector3** variable named **destination_position**. Leave its default of `0`, `0`, `0`. This one holds where the door heads as the entity enters or leaves the trigger area.
**Example**

You should now have four **Vector3** variable nodes like the following.

1. In the **Variable Manager**, do the following:

1. Drag the **open_position** node onto the canvas, then click **Get opened_position**.

1. Drag the **closed_position** node onto the canvas, then click **Get closed_position**.

1. Drag two **destination_position** nodes onto the canvas, then click **Set destination_position**.

1. On the canvas, make the following connections:

1. Wire the **Out** pin of **On Area Entered** into the **In** pin of a **Get opened_position** node.

1. Wire the **Out** pin of **On Area Exited** into the **In** pin of the **Get closed_position** node.

1. Wire the **Out** pin of **Get opened_position** into the **In** pin of the **Set destination_position** node.

1. Wire the **Vector3** pin of **Get opened_position** into the **Vector3** pin of the **Set destination_position** node.

1. Wire the **Out** pin of **Get closed_position** into the **In** pin of the other **Set destination_position** node.

1. Wire the **Vector3** pin of **Get closed_position** into the **Vector3** pin of the other **Set destination_position** node.

1. Confirm your `door.scriptcanvas` graph matches what's shown below.
**Example**


Prerequisites: [owning section or bus context](prerequisites.md).
