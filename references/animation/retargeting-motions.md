# Retargeting Motions

<a id="source-retargeting-motions-advanced-rinlocomotion-sample-animation-editor-user-interface-simplify-node-groups-with-hub-nodes-"></a> <a id="source-overview"></a> <a id="source-retargeting-motions"></a> <a id="source-retargeting-motions-1"></a>

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

Turn to the Animation Editor to retarget motions from one actor onto another actor. That lets you reuse motions you've already authored for an actor, and rough out placeholder motions on other actors while purpose-built ones are still being made. The retarget feature also matters for keeping actors scaled right. Switch it off and the receiving actor would stretch and shrink to match the original actor the motion was captured on; switch it on and the receiving actor holds its own size.

As an example, picture a human character standing six feet tall whose motions were recorded for that actor, plus a giant character standing 18 feet tall. Play the human character's motions on the giant character without retargeting, and the giant scales down to the human character's size. Switch the retarget feature on, and the giant character keeps its full 18-foot height.

**Important**
For retargeting to work, your assets **must** satisfy these requirements:
Across **every** motion, the first frame has to be the actor's bind pose. For instance, if you have an animation spanning frames 1-100, drop the actor's bind pose (skinned mesh and bones) onto frame 0.
The bone naming and the hierarchy **must** match exactly across the original actor and the actor being retargeted. The receiving actor *may* carry extra leaf bones in its hierarchy, but the two hierarchies must agree wherever retargeting actually happens.

**Note**
When the retargeted actor already shares the original actor's bone names and transforms, you can skip the retarget motions procedure entirely.

**To retarget motions**

1. In your DCC tool, place the actor's bind pose — skinning and bones included — at frame one of your motion, then export that file out to Lumberyard. For more information, see [Importing Assets into Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-importing.md).

1. Open Lumberyard Editor.

1. Within the **Asset Browser**, right-click the file you imported, and pick **Edit Settings**.

1. Within the **Fbx Settings** window, on the **Motions** tab, pick **Add Modifier**, **Motion range**.
**Note**
Should the **Motion range** modifier not show up, make sure your `.fbx` file has keyframes.

1. Under **Motion range**, work through the following:

1. Set the **Start frame** to the frame without the bind pose. For instance, if the original actor's bind pose sits on frame 0, set the **Start frame** to 1. That keeps the bind pose from playing in your motion.

1. Set the **End frame** to your motion's last frame. Going by the example in the previous step, the last frame would be 100.

1. Click **Update**.
**Note**
Should you hit an error, check the number of keyframes in your motion, and update the **End frame**.

The frame settings show up in the following example:

1. Do steps 1 through 5 again for all the motions you want to retarget.

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, in the center pane, on the **Anim Graph** tab, open your [animation graph](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-animation-graph-user-interface.md).

1. Over in the right pane, on the **Attributes** tab, select the **Retarget** check box.
**Note**
You can also toggle the retarget feature on the **Motion**, **Blend Space 1D**, and **Blend Space 2D** nodes.

1. On the **Anim Graph** tab, save your animation graph.

1. To now run your motions and animation graph on a different actor:

1. Within the **Animation Editor**, pick **File**, **Open Actor**, and select the actor to retarget.

1. In the center pane, on the **Motion Sets** tab, open the motion set holding the motions you modified earlier.

1. In the center pane, on the **Anim Graph** tab, open the animation graph you saved earlier.

1. Confirm that the actor carrying the retargeted motions and animation graph behaves like the original actor.
