# Script Canvas Functions

<a id="source-script-canvas-functions-learning-guide-more-learning-opportunities-with-script-canvas-installing-the-project-n-e-m-o-sample-"></a> <a id="source-overview"></a> <a id="source-script-canvas-functions"></a> <a id="source-script-canvas-functions-1"></a> <a id="source-creating-a-script-canvas-function"></a> <a id="source-using-a-script-canvas-function-in-a-graph"></a>

In the Script Canvas editor you can build reusable graphs known as functions, each of which then becomes available as a node in your other Script Canvas graphs. As with functions in conventional programming languages, Script Canvas functions encourage reuse and abstraction: they let you collapse a cluster of nodes that handle one task down to a single function node. You might, for example, fold a chain of nodes doing linear interpolation into a function named Interpolate, and gather the nodes that clamp acceleration into one named ClampAcceleration. On top of that, when the same logic shows up across several graphs, a function makes maintenance easier because you only edit it in one spot.

Your function takes its place beside the rest of the Script Canvas nodes in the **Node Palette**, filed under **Global Functions**.

Building a function means defining its input and output variables along with every node in between that yields the result.

**Topics**
+ [Creating a Script Canvas Function](creating-a-script-canvas-function.md)
+ [Using a Script Canvas Function in a Graph](creating-a-script-canvas-function.md)
+ [Function Example: Linear Interpolation](function-example-linear-interpolation.md)

### Creating a Script Canvas Function

Kick off a new function by choosing **File**, **New Function** in the Script Canvas editor.

Illustration: Choose File, New Function in the Script Canvas editor to start a new Script Canvas function. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-functions.md)).

There's also a second route: the function create button up in the top-right corner of the editor canvas.

Illustration: Use the function create button as an alternate method for creating a new Script Canvas function. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-functions.md)).

**Function Entry and Exit Points**
Every function needs entry and exit points. You make one by right-clicking a node's input or output execution slot and picking **Expose** from the context menu. As a rule, the entry point comes from the input execution slot of your function's first node, and the exit point from the output execution slot of its last node.

Illustration: Create an entry or exit point for a Script Canvas function by right-clicking an execution slot. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-functions.md)).

**Note**
To rename the execution slots on the function's node, edit the name field on the entry point or exit point node.

If you haven't yet settled on how an entry or exit point should tie into the rest of your function, you can instead spin one up from the toolbar buttons: [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-functions.md). Hook up its execution slot later, once you're ready.

**Function Data Parameters**
Functions can carry input and output data parameters too. Input parameters are the values handed into the function; output parameters are the values it returns. Both get defined as variables in the **Variable Manager**. A function may also hold local variables, which never appear on the function's node.

Illustration: Create function data parameters with variables in the Variable Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-functions.md)).

A variable's scope dictates whether — and where — it shows up on the function node.

| Scope | Location on Node | Usage |
| --- | --- | --- |
| Local | (None) | A variable scoped just to the function and used nowhere else. |
| In | Input slot | An input parameter — a value gets handed into the function for it. |
| Out | Output slot | A result variable whose value the function hands back as its result. |
| In / Out | Both sides | An input parameter the function may change and then return as its result. |

### Using a Script Canvas Function in a Graph

After you save a Script Canvas function, it turns up automatically in the **Node Palette** under **Global Functions**. New functions default to your project's `scriptcanvas\functions` directory. Save them in a subfolder, or under a different project directory, and that folder layout drives how the functions get sorted within **Global Functions**.

Working with a function is no different from working with any other Script Canvas node — just drag and drop it into a graph. On drop, a node representing the function appears on the canvas.

Illustration: Drag and drop functions from the Node Palette, under the Global Functions category, onto your graph. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-functions.md)).
