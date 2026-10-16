# Using Morph Targets to Deform Characters: Creating Morph Target Nodes

<a id="source-creating-morph-target-nodes"></a>

As an alternative to building a motion node with morph targets, you can drop in a **Morph Target** node to animate morph targets straight inside the animation graph.

**To create a morph target node**

1. Within the **Animation Editor**, drag the **Blend Tree** node out of the **Sources** tab in the **Anim Graph Palette** onto the animation graph.

1. In the animation graph, double-click the **Blend Tree** node. You should see a **Final Node** node along with additional nodes in the **Anim Graph Palette**.

1. Drag the **Morph Target** node out of the **Blending** tab in the **Anim Graph Palette** onto the animation graph.

1. Work through the following to add a bind pose for use as an input pose:

1. Drag the **Bind Pose** node out of the **Sources** tab in the **Anim Graph Palette** onto the animation graph.

1. Run a connection from the **Bind Pose** node's **Output Pose** to the **Morph Target** node's **Input Pose**.

1. Work through the following to add a parameter that controls the morph target's weight:

1. Drag the **Parameters** node out of the **Sources** tab in the **Anim Graph Palette** onto the animation graph.

1. In the **Parameters** pane, click the **+** icon to make a parameter.

1. Within the **Create Parameter** window, work through the following:

1. For **Value Type**, pick **FloatSlider**.

1. For **Minimum** and **Maximum**, keep the default values.

1. Click **Create**.

1. In the animation graph, work through the following:

1. Run a connection from the **Parameter** node's **Parameter** to the **Morph Target** node's **Morph Weight**.

1. Run a connection from the **Morph Target** node's **Output Pose** to the **Final Node** node's **Input Pose**.

1. In the animation graph, pick the **Morph Target** node if it isn't already selected.

1. Over in the **Attributes** pane, click **select morph targets**.

1. Within the **Morph target selection** window, pick the morph target you want imported, then click **OK**.

The morph target gets updated in the **Morph Target** node in the animation graph and in the **Attributes** pane.

1. In the **Anim Graphs** pane, activate the animation graph by double-clicking the name.

1. In the **Parameters** pane, slide the control to play the animation.


Prerequisites: [owning Using Morph Targets to Deform Characters context](prerequisites.md).
