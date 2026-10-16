# Using the Node Pane: Using the Node Pane

<a id="source-using-the-node-pane"></a> <a id="source-using-the-node-pane-1"></a>

Within the [Animation Editor](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animation.md), the **Node Pane** lists every node found in the animation sequence you have selected. Although they stand for different parts of the sequence, each entry in the **Node Pane** counts as a node. The **Node Pane** is where you add or remove UI element nodes. After you record a track, its track node shows up under the matching UI element.

At the top level sits the animation sequence node, which holds a list of its UI element nodes. Each of those UI element nodes in turn holds a list of its track nodes.

1. **Animation Sequence** node

1. **UI Element** nodes

1. **Track** nodes

![Image not found]

**To add a new UI element node**

1. Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), pick one or more elements.

1. Back in the **Animation Editor**, right-click anywhere in the node pane and pick **Add Selected UI Element(s)**.

**To remove a UI element node**
+ In the **Animation Editor**'s node pane, right-click the element node and choose **Delete**.

**To edit a track**

1. Within the **Animation Editor**'s node pane, click a track node to select it.

1. Right-click that track node and pick any of these:
   + **Copy Keys**
   + **Copy Selected Keys**
   + **Paste Keys**
   + **Disable the track**

The **Edit Sequence** tool is another way to adjust the sequence's properties directly. Through it you can set things like the start and end time, whether the sequence loops, and more.

**To open the Edit Sequence tool**
+ In the **Animation Editor**, click the **Edit Sequence** icon.

![Image not found]
