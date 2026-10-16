# Adding Variable References in Script Canvas Nodes: Adding Variable References in Script Canvas Nodes

<a id="source-adding-variable-references-in-script-canvas-nodes"></a> <a id="source-adding-variable-references-in-script-canvas-nodes-1"></a>

First appearing in Lumberyard v1.24, **variable references** offer a shortcut for getting and setting variable values right from the Script Canvas nodes that consume them. To turn any data pin into a variable reference, drop a variable onto that pin straight out of the **Variable Manager**.

**To create a variable reference**
+ Drag a variable out of the Variable Manager onto a data input pin for an input reference, or onto a data output pin for an output reference.
Illustration: Create a variable reference by dragging a variable from Variable Manager onto a Script Canvas node's data pin. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-adding-variable-references.md)).

An input reference behaves just like a **Get** variable node, reading the variable's value at the moment the node runs.

An output reference behaves just like a **Set** variable node, writing that slot's output to the named variable at the moment the node runs.
**Note**
Renaming the variable still works while variable references to it exist. You may, though, find that the new variable name doesn't show up right away in the nodes that hold the reference. To refresh how the node displays its variable name references, hover over the node with your pointer, or close and reopen Script Canvas.

**To select a different variable reference**

1. Click the gear button next to the variable name on the data pin.

1. Pick a different variable from the list.
Illustration: Change the variable in a variable reference by choosing the gear button next to the variable name on the data pin and selecting a different variable from the list. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-adding-variable-references.md)).

**To convert a variable reference back to a value or into a variable node**
+ Do one of the following:
  + Double-click the data pin name to flip between a reference and a value.
  + Right-click the data pin and pick **Convert to Value** to put that data pin back to a value.
  + Right-click the data pin and pick **Convert to Variable Node** to make a **Get** variable node from a data input pin, or a **Set** variable node from a data output pin.
Illustration: Convert a variable reference back to a value or to a variable node by right-clicking on the data pin and choosing from the Convert options. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-adding-variable-references.md)).

**To convert a data pin into a variable reference**

1. Do one of the following:
   + Double-click the data pin name to flip between a value and a reference.
   + Right-click the data pin and pick **Convert to Reference**.
Illustration: Convert a data pin to use a variable reference by right-clicking on the pin and choosing Convert to Reference. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-adding-variable-references.md)).

1. Use the gear button beside the variable name field that shows up and choose a variable to reference.
**Tip**
A faster route to a variable reference is dragging a variable from the **Variable Manager** onto the data pin.

**To convert a variable node into a variable reference**
+ Do one of the following:
  + Right-click a **Get** variable node and pick **Convert to References**. That turns the node into a variable reference on the node that follows it.
**Note**
When the **Get** variable node's data output isn't wired to another node, the variable node gets deleted.
  + Right-click a **Set** variable node and pick **Convert to References**. That turns the node into a variable reference on the node that precedes it.
**Note**
When the **Set** variable node's data input isn't wired to another node, the variable node gets deleted.
Illustration: Convert a variable node into a variable reference on a data pin by right-clicking on the variable node and choosing Convert to References. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-adding-variable-references.md)).
