# Using Script Events in Script Canvas: Using Script Events in Script Canvas, Script Events in the Node Palette, Sending Events, Handling Events

<a id="source-using-script-events-in-script-canvas"></a> <a id="source-using-script-events-in-script-canvas-1"></a> <a id="source-script-events-in-the-node-palette"></a> <a id="source-sending-events"></a> <a id="source-handling-events"></a>

Because Script Canvas watches for and picks up script event assets, any script event you define becomes usable there right away.

### Script Events in the Node Palette

By default, your script event assets show up under the **Script Events** category of the Script Canvas editor **Node Palette**.

**Note**
Want a different category name? Within the Asset Editor, pull up the script event's asset definition and edit its `Category` property.

### Sending Events

Dropping a **Send** *method_name* node into a Script Canvas graph is how you fire an event.

**To send an event**

1. Drag the method you'd like to send and drop it onto the Script Canvas graph.

1. From the context menu, pick **Send** *method_name*.

A send node for that method shows up on the graph.

1. Wire this node into the relevant logic and data inputs. As the Script Canvas graph runs, the event travels to whatever entities or systems the node connects to.

### Handling Events

Dropping a **Receive** *method_name* node into a Script Canvas graph is how you handle an event.

**To handle an event**

1. Drag a script event method onto the canvas and drop it there.

1. From the context menu, pick **Receive** *method_name*.

A handler node for that method shows up on the graph.

1. Wire your event-handling logic into the node's **Out** pin.

1. Connect the data pin wherever needed.
