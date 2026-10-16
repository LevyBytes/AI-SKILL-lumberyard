# Commenting Nodes: Commenting Nodes, Adding Comment Nodes, Adding Block Comment Nodes, Changing Comment Node Font Settings

<a id="source-commenting-nodes"></a> <a id="source-commenting-nodes-1"></a> <a id="source-adding-comment-nodes"></a> <a id="source-adding-block-comment-nodes"></a> <a id="source-changing-comment-node-font-settings"></a>

Annotating a script with comments lets you document how it behaves.

**Contents**
+ [Adding Comment Nodes](commenting-nodes.md)
+ [Adding Block Comment Nodes](commenting-nodes.md)
+ [Changing Comment Node Font Settings](commenting-nodes.md)

### Adding Comment Nodes

Think of a **Comment** node as a free-floating text block you can reposition anywhere on the **Script Canvas** editor canvas.

**To add a Comment node to your script**

1. Inside the **Script Canvas** editor, take either of these routes:
   + From the **Node Palette**, click **Utilities**, then drag the **Comment** node onto your script.
   + Alternatively, right-click your script and pick **Add Comment**.

1. Double-click the node, then type in your description.
Illustration: Use the Comment node to add useful notes about your script. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-block-commenting.md)).

1. Removing a **Comment** node can be done either way:
   + Highlight the node and hit **Delete**.
   + Or right-click it and pick **Delete Node**.

### Adding Block Comment Nodes

A **Block Comment** node works much like the **Comment** node, with the added ability to wrap other nodes so you can split a script into labeled sections. Dropping nodes inside a **Block Comment** node lets you mark off a region or color-code the parts of your script.

**To add a Block Comment node to your script**

1. Inside the **Script Canvas** editor, choose one of the following:
   + From the **Node Palette**, click **Utilities** and drag the **Block Comment** node onto your script.
   + Right-click the canvas and pick **Create Block Comment**.
   + With several nodes already selected, right-click the canvas and pick **Create Block Comment for Selection**.

1. On the **Block Comment** node, double-click its header and type a description.

1. Resize the node by dragging its corners.

1. Pull your nodes into the **Block Comment** node, or stretch the **Block Comment** node out so it encloses them.
**Example**

Below, a **Block Comment** node groups several other nodes together.
Illustration: Use the Block Comment node to organize the nodes in your script. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-block-commenting.md)).

1. Dragging the **Block Comment** node header relocates everything at once — every node held inside moves with it.

1. To delete the node, take either route:
   + Select the **Block Comment** node header and press **Delete**.
   + Right-click the **Block Comment** node header and pick **Delete Node**.
**Note**
The nodes contained within the **Block Comment** node stay in place.

### Changing Comment Node Font Settings

Adjusting font settings on comment nodes is a handy way to label and organize a script. Whatever you set applies across the whole comment — there's no way to format individual portions separately.

**To change the font settings for comment nodes**

1. In the **Script Canvas** editor, choose **View**, **Node Inspector**.

1. Then do one of the following:
   + With a **Comment** node, select the node itself.
   + With a **Block Comment** node, select its header.

1. From the **Node Inspector**, the following adjustments are available:
Illustration: Use the Node Inspector to change font settings for comment nodes. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-block-commenting.md)).
   + **Comment** – Enter the comment text for the node.
   + **Font Color** – Enter a value, or pick a color with the **Color Picker**.
   + **Font Family** – Enter a font family name, for instance Arial.
   + **Pixel Size** – Sets the size of the font.
   + **Weight** – Sets how heavy the font is, such as bold.
   + **Style** – Sets the font style, such as italics.
   + **Vertical Alignment** – Sets how the comment aligns vertically, for example bottom.
   + **Horizontal Alignment** – Sets how the comment aligns horizontally, for example center.
   + **For Block Comment Frame** – Enter a value, or pick a color with the **Color Picker**.
