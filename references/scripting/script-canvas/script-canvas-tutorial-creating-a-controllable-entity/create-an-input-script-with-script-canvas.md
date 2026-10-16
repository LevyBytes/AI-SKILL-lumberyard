# Script Canvas Tutorial

<a id="source-step-3-create-an-input-script-with-script-canvas"></a> <a id="source-step-4-assign-the-script-to-your-entity-and-test-the-script"></a>

With the sphere now carrying physics and an input mapping, you're ready to author your first script in the **Script Canvas** editor.

**To create an input script**

1. In Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. From the **Script Canvas** editor, choose **File**, **New Script**.

1. Once the graph has loaded, choose **File**, **Save As**.

1. In the **Save As** dialog box, set **File name** to **player**, then click **Save**.

1. In the **Node Palette**, type **input** into the search box.
**Note**
Right-clicking an empty spot on the graph also brings up the node list.

1. Under **Gameplay**, **Input**, drag **Input Handler** out of the **Node Palette** onto the graph. **Input Handler** is an event node: when an event fires, it relays a message into the graph.

1. Set **Event Name** to **move_y**. This points the node at the input event to listen for.

1. In the **Node Palette**, type **Print** into the search box.

1. Under **Utilities**, **Debug**, drag **Print** out of the **Node Palette** onto the graph. **Print** is an action node. Running an action node carries out tasks such as requesting, setting, manipulating data, and firing functions. Action nodes additionally write data to the editor console, letting you inspect values while the script runs.

1. Wire the **Held** pin of **Input Handler** into the **In** pin of the **Print** node. This connection makes the **Print** node run after the input handler receives a held event.

1. Wire the **Value** pin of **Input Handler** into the **Value** pin of the **Print** node. This connection passes the input event value from the input handler into the first argument of the **Print** node.
**Note**
Execution on a node always runs left to right.
Data always enters on a node's left side and leaves from its right.
For more, see [Inputs, Outputs, and Connection Types](../understanding-script-canvas-nodes/inputs-outputs-and-connection-types.md).

1. Confirm your `player.scriptcanvas` file matches what's shown below.

1. In the **Script Canvas** editor, choose **File**, **Save**, or press **Ctrl+S**.

### Step 4: Assign the Script to Your Entity and Test the Script

The script you built reports the value of the input event. Now attach it to your entity and put it to the test.

**Note**
The tutorial's keyboard input won't register over a remote desktop session.

**To assign and test your script**

1. In Lumberyard Editor, select the **Player** entity you created.

1. In the **Entity Inspector**, click **Add Component**, then pick the **Script Canvas** component.

1. Under **Script Canvas**, click the browse (**...**) button, choose the `player.scriptcanvas` file, and click **OK**.

1. Open the console window by pressing **`**, or by choosing **Tools**, **Console**.

1. Press **Ctrl+G** to switch into game mode.

1. Fire your input event by pressing **W** and then **S**. Whenever the `move_y` event triggers, the **Console** pane in Lumberyard Editor prints the input event's value. Here it shows `1` for **W** and `-1` for **S**.

1. Once you've finished testing, press **Esc**.


Prerequisites: [owning section or bus context](prerequisites.md).
