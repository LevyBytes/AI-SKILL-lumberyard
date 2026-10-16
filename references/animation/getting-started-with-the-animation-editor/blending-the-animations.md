# Getting Started with the Animation Editor: Step 3: Blending the Animations

<a id="source-step-3-blending-the-animations"></a>

The procedure below has you put the blend tree node to work building your blend tree, which mixes the walk and run animations together.

**To blend the animations**

1. In the animation graph, double-click the **BlendTree0** node.

1. Right-click the grid and pick **Create Node**, **Sources**, **Motion**.

1. Pick the **Motion1** node.

1. Over in the **Attributes** pane, choose **Select motions**.

1. Within the **Motion Selection Window**, pick `jack_strafe_walk_forwards_zup`, then click **OK**.

The attributes for the **Motion1** node ought to look like this:

1. In the animation graph, right-click the grid and pick **Create Node**, **Sources**, **Motion**.

1. Pick the **Motion2** node.

1. Over in the **Attributes** pane, click **Select motions**.

1. Within the dialog box, pick `jack_strafe_run_forwards_zup`, then click **OK**.

The attributes for the **Motion2** node ought to look like this:

1. Right-click the grid and pick **Create Node**, **Blending**, **Blend Two**.

1. Pick the **BlendTwo0** node.

1. In the **Attributes** pane, for **Sync Mode**, pick **Full Clip Based**.

1. For the **Motion1** node, pick the **Output Pose** box and drag the connector over to the **Pose 1** input of the **BlendTwo0** node.

1. For the **Motion2** node, pick the **Output Pose** box and drag the connector over to the **Pose 2** input of the **BlendTwo0** node.

1. For the **BlendTwo0** node, pick the **Output Pose** box and drag the connector over to the **Input Pose** of the **FinalNode0** node.

Your blend tree ought to look like the following:

1. Right-click the grid and pick **Create Node**, **Sources**, **Parameters**.

1. Right-click the grid and pick **Create Node**, **Math**, **Smoothing**.

1. For the **Parameters0** node, pick the **speed** output box and drag the connector over to the **Dest** input box of the **Smoothing0** node.

1. For the **Smoothing0** node, pick the **Result** output box and drag the connector over to the **Weight** input box of the **BlendTwo0** node.

Your blend tree ought to look like the following:

1. Within the **Animation Editor**, pick **File**, **Save All**. Then, in the dialog box, click **OK**.

1. Browse to the `/SamplesProject/AnimationSamples/Simple_JackLocomotion` directory. For the file name, type **quickstart**, then click **Save** to save the workspace.

1. On the **Anim Graph** tab, click the **Play** button. Your character should now animate in the idle mode.

1. In the **Parameters** pane, slide the **speed** control to the right to make Jack walk. Slide it further right to make Jack run.

Prerequisites: [owning Getting Started with the Animation Editor context](creating-a-motion-set.md).
