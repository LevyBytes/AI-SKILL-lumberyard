# Understanding Script Canvas Nodes

<a id="source-understanding-script-canvas-nodes-setting-entity-targets-script-canvas-tutorial-shooting-a-target-by-spawning-entities-and-detecting-collisions"></a> <a id="source-overview"></a> <a id="source-understanding-script-canvas-nodes"></a> <a id="source-understanding-script-canvas-nodes-1"></a> <a id="source-inputs-outputs-and-connection-types"></a> <a id="source-making-connections"></a> <a id="source-variable-nodes"></a> <a id="source-event-nodes"></a> <a id="source-sender-nodes"></a>

Every Script Canvas node is built from three parts: a title bar, its inputs, and its outputs.

**Title Bar** – Sits in a colored band running across the top of the node. Some nodes add a subtitle to it, though many do without.

**Inputs** – Run down the left edge of the node. An input is either an execution (logic) input or a data input. Execution inputs make the node fire, while data inputs feed it the values it needs to process or to make decisions.

**Outputs** – Run down the right edge of the node. Like inputs, they come in execution and data varieties.

### Inputs, Outputs, and Connection Types

Lumberyard works with two principal pin-and-connection kinds. One set of inputs and outputs governs the path of logic and the sequence of execution; the other set carries data from node to node.

**Logic inputs, outputs, and connections**
Triangular inputs and outputs on each node drive how a script runs, fixing the order of execution. A **Script Canvas** script begins running once the entity carrying it is activated. Each node takes input on its left, and after it completes it triggers whatever nodes are wired to its outputs on the right.
When one output logic pin feeds several connections, those logic branches run one after another, ordered by when each connection was made, oldest first. Need a particular order? Enforce it with a single logic flow or with a **Sequencer** node.
When an incoming logic pin has several connections, the node fires once per trigger of the logic flow. So a node wired to three other nodes in a script ends up running three separate times.

**Data inputs, outputs, and connections**
Data connections let scripts move values between nodes for reading and writing. A value is read off the right side of one node and applied to the left side of another.

### Making Connections

Pins connect only to pins of the same kind. Logic pins join only to logic pins, and a data pin joins only to a data pin of the matching type. Mismatched pins, such as a logic pin and a data pin, cannot be wired together.

**To make a connection**

1. On the **Script Canvas** editor canvas, drag from one node's input pin over to another node's output pin. A connecting line appears between them.

1. To shift a connection onto a different pin, grab the end of the line off one pin and drop it on another.

Removing a connection is done by right-clicking it and choosing **Delete**. Alternatively, hold **Alt** and click the connection to remove it.

### Variable Nodes

Variable nodes give Script Canvas a way to read from or write to particular variables.

Another route for reading or writing a variable is a variable reference placed on a node's data pin.

To learn more about variables in Script Canvas, see [Managing Script Canvas Variables](../managing-script-canvas-variables/adding-and-configuring-variables.md).

For details on building variable references, see [Adding Variable References in Script Canvas Nodes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-adding-variable-references.md).

### Event Nodes

Through Lumberyard's [Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md), events travel in both directions, so Script Canvas supplies sender nodes and receiver nodes.

### Sender Nodes

A sender either delivers an event straight to one entity or broadcasts it to every entity that is listening for and willing to handle that event. Most events can be addressed, meaning they can target a specific entity. Since entities are the usual destination, `Entity Id` is the most common address type, but other address types are available too.

The example below relies on Light events to build a sender node.

**To create a sender node**

1. Type **Light** into the **Node Palette** search box. Light-related nodes appear in the results.

In the **Node Palette**, the dark blue rows are sender events. Every Light-related sender event offers a way to talk to, set up, or change how a particular Light component behaves. Any of these Light sender events can be dispatched to an entity that carries a Light component. If the entity owning the Script Canvas graph also carries a Light component, it can send the event to itself.

1. Drag **Turn On** or **Turn Off** onto the canvas to make a sender node.

A sender node's **Source** pin names the entity doing the sending. It defaults to **Self**, so Light events go to the same entity the Script Canvas component lives on. You can repoint the source to any entity in the game world, though.

The **State** pin holds a Boolean that drives the light's state.
