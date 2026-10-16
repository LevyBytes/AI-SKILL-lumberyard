# Script Canvas Editor Interface: Script Canvas Editor Interface, Additional Tools

<a id="source-script-canvas-editor-interface"></a> <a id="source-script-canvas-editor-interface-1"></a> <a id="source-additional-tools"></a>

The **Script Canvas** editor opens straight from Lumberyard Editor.

**To open the Script Canvas editor**

1. In Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. Choose **File**, **New Script**, or drag a node out of the **Node Palette** and drop it onto the canvas.

Illustration: Use the Script Canvas editor in Lumberyard to create connections for nodes. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/script-canvas-editor-interface.md)).

The **Script Canvas** editor lets you do the following:

1. Through the menu bar, you can:
   + Create, save, and open scripts.
   + Cut, copy, or undo your actions.
   + Adjust the **Script Canvas** editor view.

1. Switch among scripts using the tabs.

1. Search for nodes within the **Node Palette**.

1. Drag a node from the **Node Palette** onto the canvas, or right-click the canvas to summon the menu.

1. Set parameter values directly on a node.

1. Drag from one node's input pin to another node's output pin; the line drawn becomes a connection between the two.

1. The **Variable Manager** lists the variables your script uses. There you can add or remove variables and assign their default values. Dragging a variable from the **Variable Manager** onto the script creates **Get**, **Set**, or **OnValueChanged** nodes.

1. Through the **Node Inspector**, you can review and change a selected node's properties.

### Additional Tools

A few more menus and tools round out the **Script Canvas** editor.

**Bookmarks**
Review and edit the bookmarks you've saved. Bookmarks let you stash locations on a script and then jump to them with keyboard shortcuts. See [Adding Bookmarks for Script Canvas](adding-bookmarks-for-script-canvas.md) for more.

**Comments**
Drop free-floating text blocks onto the Script Canvas editor canvas. See [Commenting Nodes](commenting-nodes.md) for more.
