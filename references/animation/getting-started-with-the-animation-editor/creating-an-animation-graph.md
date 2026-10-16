# Getting Started with the Animation Editor: Step 2: Creating an Animation Graph

<a id="source-step-2-creating-an-animation-graph"></a>

The procedure below has you build an animation graph along with its nodes.

**To create an animation graph**

1. On the **Anim Graph** tab, click the **+** icon to make an animation graph.

1. Click the **Save** icon.

1. Browse to the `/SamplesProject/AnimationSamples/Simple_JackLocomotion` directory. For the file name, type **quickstart**, then click **Save** to save the `quickstart.animgraph` file.

1. On the **Anim Graph** tab, right-click the grid, then pick **Create Node**, **Sources**, **Motion**.

1. Pick the **Motion0** node and, in the **Attributes** pane, click **Select motions**. Within the dialog box, pick `Jack_Idle_ZUp.fbx`, then choose **OK**.

1. Right-click the grid, then pick **Create Node**, **Sources**, **Blend Tree**.

1. From the **Motion0** node, click and drag a line over to the **BlendTree0** node. A transition line with an arrow ties the nodes together.

1. From the **BlendTree0** node, click and drag a line over to the **Motion0** node.

1. In the **Parameters** pane, click the **+** icon to make a parameter.

1. Leave the **Value type** parameter on its default, **Float (slider)**.

1. For **Name**, rename `Parameter0` to **speed**.

1. Click **Create**.

1. In the animation graph, pick the transition line running from the **Motion0** node into the **BlendTree0** node.

1. Over in the **Attributes** pane, click **Add condition**.

1. Within the **Select a Condition** dialog box, pick **Parameter Condition**, then click **Add Condition**.

1. In the **Attributes** pane, under **Parameter Condition**, click **Select parameter** and pick **speed**.

1. For **Test Function**, leave the default value of **param > testValue**. What this means: once the speed climbs above zero, the idle motion gives way to the blend tree, and the character starts moving.

1. In the animation graph, pick the transition line running from the **BlendTree0** node into the **Motion0** node.

1. Over in the **Attributes** pane, click **Add condition**.

1. Within the **Select a Condition** dialog box, pick **Parameter Condition**, then click **Add Condition**.

1. In the **Attributes** pane, under **Parameter Condition**, click **Select parameter**. Pick **speed**, then click **OK**.

1. For **Test Function**, pick **param == testValue**. What this means: once the speed drops back to zero, the motion returns to idle, and the character stops moving.


Prerequisites: [owning Getting Started with the Animation Editor context](creating-a-motion-set.md).
