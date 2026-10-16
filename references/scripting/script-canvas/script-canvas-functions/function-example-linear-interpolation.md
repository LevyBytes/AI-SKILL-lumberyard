# Script Canvas Functions: Function Example: Linear Interpolation

<a id="source-function-example-linear-interpolation"></a>

For this walkthrough we'll build a linear interpolation function, captured by the formula *Result = Start + Time * (End - Start)*.

Along the way you'll pick up how to:
+ Set up a function's entry and exit points
+ Add input parameter slots
+ Define return values

When you're done, the function graph should resemble this:

Illustration: Once you work through every step here, the result is a function that performs linear interpolation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-functions.md)).

1. Begin a new function via **File**, **New Function**, or with the function create button in the canvas's top-right corner.

1. In **Variable Manager**, add these four variables:
   + **Start**
   + **End**
   + **Time**
   + **Result**

1. Give *Start*, *End*, and *Time* a **scope** of **In** — those become your input parameters.

1. Give *Result* a **scope** of **Out** — that becomes your return value.

1. Add the **Subtract**, **Multiply**, and **Add** nodes to your canvas, wiring them together the way the earlier image lays out.

1. With [variable references](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-adding-variable-references.md), carry out the following:

1. On the **Subtract** node, point one input at *End* and the other at *Start*, subtracting *Start* from *End*.

1. On the **Multiply** node, feed in the subtraction's result alongside a reference to *Time*, multiplying *(End - Start)* by *Time*.

1. On the **Add** node, take the multiplication's result and reference the *Start* variable so the two get added together. Then reference the *Result* variable in the result slot so the final value lands in *Result*.

1. Create entry and exit points for your function.

1. Right-click the **Subtract** node's **In** slot and pick **Expose** from the context menu.

1. (Optional) Rename that entry point node to **In**, keeping in line with how node input execution slots are conventionally named.

1. Right-click the **Add** node's **Out** slot and pick **Expose** from the context menu.

1. (Optional) Rename that exit point node to **Out**, keeping in line with how node output execution slots are conventionally named.

1. Lastly, use **File**, **Save** to save the function under the name **Interpolate**. It's now ready to drop into a Script Canvas graph:
Illustration: Drop a function into a Script Canvas graph and it shows up as a node whose label is taken from the function's filename. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-functions.md)).


Prerequisites: [owning command, object or section context](creating-a-script-canvas-function.md).
