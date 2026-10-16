# Director \(Scene\) Node: Director \(Scene\) Node, Director (Scene) Node

<a id="source-director-scene-node"></a> <a id="source-director-scene-node-1"></a>

The **Director (Scene)** node carries a camera track that names the live camera for a track view sequence. Beneath the **Director** node you can place sequence-specific nodes — **Depth of Field** or **Comment**, for instance — that override the matching nodes set at the sequence level.

**To add a Director node in the Track View**

1. From Lumberyard Editor, open **Tools**, **Track View**.

1. Within the Track View, click the **Add Sequence** [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-track-view-nodes-director.md) icon.

1. In the **Add New Sequence** dialog box, type a name for your sequence and click **OK**.

1. Right-click your sequence and choose **Add Director (Scene) Node**.

1. Right-click the **Director** node and click **Add Track**.

1. Pick the track and double-click to drop the key onto its highlighted timeline row.

1. Double-click the green marker and, beneath **Key Properties**, type a value into **Value**.

The tracks below can be added to the **Director** node, after which you set their key properties.
**Director Node Tracks and Key Properties**
[[See the AWS documentation website for more details]]

**Note**
Several **Director** nodes can live in one scene, yet only a single **Director** node is live at a time.
To switch the live **Director** node, right-click the node and choose **Set as Active Director**. Deactivating a **Director** node shuts off every child node animation under it. That's handy when you want to flip animation on and off for particular objects inside the same track view sequence.
