# Pose Subtract Node: Pose Subtract Node, Pose Subtract Node Attributes

<a id="source-pose-subtract-node"></a> <a id="source-pose-subtract-node-1"></a> <a id="source-pose-subtract-node-attributes"></a>

What the **Pose Subtract** node does is take **Pose 2** out of **Pose 1**. A **Pose Subtract** node hands back the delta between the two (**Pose 1** – **Pose 2**).

**Note**
The **Pose Subtract** node is one way to produce an additive pose. You can then hand that pose to the **Blend Two Additive** node at runtime without authoring it by hand in a DCC. You can't, however, feed the **Pose Subtract** node's output into the **Blend Two (Legacy)** node, because **Blend Two (Legacy)** is built to take a bind pose rather than a pose that's already a delta or additive pose.

**To use the **Pose Subtract** node**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Build a [blend tree](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-creating-blend-trees.md).

1. Open the blend tree node you just made by double-clicking it.

1. Choose the **Anim Graph Palette** tab, then switch to the **Blending** tab.

1. Drag a **Pose Subtract** node onto the animation graph.

1.

Wire nodes up to these inputs and the output:
   + **Pose 1** – The base pose.
   + **Pose 2** – The pose that gets subtracted from the base pose.
   + **Output Pose** – What the subtraction yields (**Pose 1** - **Pose 2**).

### Pose Subtract Node Attributes

For the attribute settings the blend node types hold in common, refer to [Blend Node Attributes](blending-poses-with-blend-nodes.md).
