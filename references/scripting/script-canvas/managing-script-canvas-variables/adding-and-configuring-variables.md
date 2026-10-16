# Managing Script Canvas Variables

<a id="source-managing-script-canvas-variables"></a> <a id="source-managing-script-canvas-variables-1"></a> <a id="source-adding-and-configuring-variables"></a> <a id="source-setting-default-values-for-variables"></a> <a id="source-creating-get-or-set-variable-nodes"></a> <a id="source-creating-value-changed-nodes"></a>

The **Variable Manager** displays every variable your Script Canvas graph uses. Those variables hold the custom data your game logic depends on — you might lean on them to build counters, keep entity references, set a direction, or define a color.

**Topics**
+ [Adding and Configuring Variables](adding-and-configuring-variables.md)
+ [Setting Default Values for Variables](adding-and-configuring-variables.md)
+ [Creating Get or Set Variable Nodes](adding-and-configuring-variables.md)
+ [Creating Value-Changed Nodes](adding-and-configuring-variables.md)
+ [Deleting Variables](deleting-variables.md)
+ [Using Container Types (Arrays and Maps)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-containers.md)

### Adding and Configuring Variables

Dropping a variable into the graph is what declares it and gives it an initial value.

**To add and configure a variable**

1. In the **Script Canvas** editor, open an existing Script Canvas graph or make a new one.

1. In the **Variable Manager**, click **Create Variable** and then pick the variable type you want. You can type in the search box to narrow the list of types.
**Note**
By default, the most common variable types are pinned at the top of the list. You're free to tailor that pinned set to the types you reach for most: click the box to the left of any variable type to pin or unpin it.
Illustration: Choose from variable types in the Script Canvas Variable Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-managing-variables.md)).

1. Over in the **Node Inspector**, set up the properties for your variable.
Illustration: Configure variable properties in the Script Canvas Node Inspector. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-managing-variables.md)).

Say you add a **Color** variable — then you can do the following:
   + For **Name**, type a name that identifies the color variable. Double-clicking the name in the **Variable Manager** also lets you rename it.
   + For **Color**, type an RGB value or use the color picker.
   + For **Display Order**, type the relative position where you'd like the variable to sit in the Script Canvas editor, or leave it at the default of -1.
   + For **Scope**, pick **In** to surface the variable's property and value beneath the assigned **[Script Canvas](../script-canvas.md)** component in the **Entity Inspector**; leaving the default of **Local** instead keeps that variable confined to the graph alone.
**Note**
This lets a single Script Canvas graph serve more than one entity while still tailoring part of the graph per entity. Once you change the variable's value on a component, that value wins out over whatever default the graph specifies.
Illustration: Example of Color variable properties in the Script Canvas Node Inspector. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-managing-variables.md)).

1. In the **Script Canvas** editor, choose **File**, **Save** to keep your changes.

### Setting Default Values for Variables

A variable's default value can be set from either the **Node Inspector** or the **Variable Manager**.

**To set variable values**

1. In the **Variable Manager**, click the variable you'd like to change. Use the search box to filter down the graph's variables.

1. Take either of these routes to update your variable's properties:
   + In the **Node Inspector**, adjust the variable values as you see fit.
Illustration: Set the variable default values in the Node Inspector. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-managing-variables.md)).
   + In the **Variable Manager**, change certain variable values directly — they sit in a third column and can be clicked or double-clicked.
Illustration: Set the variable default values in the Variable Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-managing-variables.md)).

1. In the **Script Canvas** editor, choose **File**, **Save** to commit your changes to the graph.

### Creating Get or Set Variable Nodes

Get and set variable nodes are how you read or write a variable's value.

**To create get or set variable nodes**
+ Take any of these routes:
  + Drag the variable out of the **Variable Manager** onto the canvas, then choose **Get *variable name*** or **Set *variable name***.
  + Right-click the variable in the **Variable Manager** and choose **Get *variable name*** or **Set *variable name***.
Illustration: Right-click to create a get or set variable in the Script Canvas Variable Manager. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-managing-variables.md)).
  + Or use these keyboard shortcuts:
    + Hold **Shift** while dragging the variable from the **Variable Manager** to the canvas to make a get variable node.
    + Hold **Alt** while dragging the variable from the **Variable Manager** to the canvas to make a set variable node.

### Creating Value-Changed Nodes

**OnVariableValueChanged** (value-changed) event nodes let you respond when a variable's value changes.

**To create value-changed nodes**
+ Take either route:
  + Drag the variable from the **Variable Manager** onto the canvas, then choose **On *variable name* Changed**.
Illustration: Drag a variable from the Script Canvas Variable Manager to the canvas to create an on-value-changed node. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-managing-variables.md)).
  + Add a fresh **OnVariableValueChanged** event node to your graph and point its **Source** field at a variable using the field's gear button. For help dropping a node onto a graph, see [Adding and Connecting Nodes](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-working-with-nodes-adding-and-connecting.md).
Illustration: Set the Source field of an OnVariableValueChanged event node using the field's gear button. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-managing-variables.md)).
