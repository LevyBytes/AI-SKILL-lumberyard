# Script Canvas Concepts and Terms: Script Canvas Concepts and Terms

<a id="source-script-canvas-concepts-and-terms"></a> <a id="source-script-canvas-concepts-and-terms-1"></a>

Here is the vocabulary you'll encounter throughout **Script Canvas**:

**Script**
Combine nodes, their properties, and the connections between them, and the result is a visual script.

**Node**
Nodes are the building blocks — data, events, and actions — from which you assemble logic and behavior in **Script Canvas**.

The node types break down as follows:

*Event nodes*
These hook into event bus (EBus) handlers so they can wait for something to happen — stepping into a trigger area, bumping into an object, switching off a light, or a game tick.
For details on the EBus interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

*Action nodes*
These move data to or from an EBus. Typical jobs include reading an entity's mass, switching on a light, updating the text on a UI element, or playing an animation.
For details on the EBus interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

*Variable and data nodes*
These hold the custom data your game logic needs. Reach for them to build counters, keep entity references, set a direction, define a color, and the like. You drop variable nodes into a script to declare and initialize a variable, then read or write its value with get and set nodes.
The data types you'll work with most in **Script Canvas** are:
+ Boolean
+ Color
+ Entity
+ Number
+ String
+ Transform
+ Vector 2/3/4

*Logic*
Logic nodes cover comparisons and timing. Use them to test whether two values match, to steer when nodes run, to pause a node for a set duration, and more.

*Math*
Math nodes handle calculations — arithmetic, geometry, algebra, calculus, and so on.

*Debugging*
Debugging nodes confirm a script behaves the way you expect. Use them to dump data to the console or viewport and to surface errors. They pass execution flow along but are skipped in release builds.

*User defined*
You can author your own nodes tailored to your project. For more, see [Creating Custom Nodes in Script Canvas](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-custom-nodes.md).

**Node Palette**
The **Node Palette** is a searchable catalog of nodes. By default it sits docked on the left side of the **Script Canvas** editor.

**To display the Node Palette**

1. From Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. In the **Script Canvas** window, do one of the following:
   + Choose **Tools**, **Node Palette**.
   + Press **Ctrl+Shift+L**.
**Note**
With a script already open, right-clicking the canvas brings up the menu too.

**Node Inspector**
The **Node Inspector** surfaces a node's properties, which you can edit either there or right on the node itself. This window is hidden in the editor by default.

**To display the Node Inspector**

1. Open [**Script Canvas**](../../engine-apis/lumberyard-programming-concepts-and-resources/entities-and-components.md).

1. Do one of the following:
   + Click **Tools**, **Node Inspector**.
   + Press **Ctrl+Shift+I**.
