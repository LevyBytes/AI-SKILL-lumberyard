# Understanding Script Canvas Nodes: Receiver Nodes, Displaying and Using Connection Controls

<a id="source-receiver-nodes"></a> <a id="source-displaying-and-using-connection-controls"></a>

A receiver carries out some behavior whenever it picks up a given event.

The example below builds a receiver node for a Light event.

**To create a receiver node**

1. Type **Turn** into the **Node Palette** search box.

Among the results, event receivers such as **Turned Off** and **Turned On** are marked with a light blue icon.

1. Drag **Turned On** onto the canvas to make a receiver node.

A receiver node's **Source** pin names the entity the event arrives from. It defaults to **Self**, meaning the node picks up Light events for the same entity the Script Canvas component lives on. You can retarget it to any entity in the game world.

Starting with Lumberyard v1.24, the target can instead be set through a [variable reference](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-adding-variable-references.md). Each time that variable changes, the EBus handler resyncs the Source to whatever the variable reference holds.

1. Click **Add/Remove Events**.

Since a receiver node typically bundles several events, clicking **Add/Remove Events** lets you review and add whichever event receivers a component offers. Here the Light component surfaces two: **Turned Off** and **Turned On**.

1. Select the **Turned Off** check box so the **Turned Off** event joins the receiver node.

A second blue band shows up in the node. It is now watching for both the **Turned On** and **Turned Off** events.

1. Click **Add/Remove Events** once more and clear the **Turned Off** check box. That drops the **Turned Off** event from the receiver node.

#### Displaying and Using Connection Controls

Each receiver node carries connection-related pins, or controls, that stay hidden until you reveal them. With these controls you decide when an event is connected or disconnected (connected meaning the event is ready to receive, disconnected meaning it is not). They can also signal you on a successful connect, a disconnect, or an error.

The example below works with the Light component **Turned On** event node.

**To enable and use Display Connection Controls**

1. Make sure **Node Inspector** is showing. In Script Canvas editor, choose **View**, **Node Inspector**, or press **Ctrl+Shift+I**.

1. Click the Light **Turned On** node so it is selected.

1. In **Node Inspector**, select **Display Connection Controls**.

The Light component **Turned On** receiver node grows to reveal its connection-related pins.
   + **Connect** and **Disconnect** – The **Disconnect** pin keeps the receiver node from connecting. When you want the event connected and ready to receive, use the **Connect** pin.

These two pins come in handy especially with the **On Tick** event. Say you have a heavy operation you'd rather not run on every game tick; you can keep the **On Tick event** disconnected until you actually need it.
**Note**
Once you turn on a receiver node's **Display Connection Controls** property, the node stops connecting on its own. Script Canvas takes this as a sign that you intend to dictate when the connection happens.
   + **OnConnected** – Fires upon a successful connect. Handy when you want execution to keep flowing down the connection path the moment the connection is made.
   + **OnDisconnected** – Fires upon a successful disconnect. Handy when you want execution to keep flowing down the disconnection path the moment the connection is made.
   + **OnFailure** – An event won't connect when it needs a source and none, or an invalid one, is supplied. The **OnFailure** pin surfaces diagnostic detail you can use to confirm whether address data reached the **Source** pin of the receiver node correctly.

**Example**
The example below enables **Display Connection Controls** on the **On Tick** event receiver node. At the start of the graph's life the **Tick** event sits disconnected. Once the light switches on, the example randomizes the light's color on every tick.


Prerequisites: [owning section or bus context](inputs-outputs-and-connection-types.md).
