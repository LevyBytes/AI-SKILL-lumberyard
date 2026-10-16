# Creating Additive Animations: Creating Additive Animations

<a id="source-creating-additive-animations"></a> <a id="source-creating-additive-animations-1"></a>

Additive animations are ones you layer on top of a base animation. A common use is dropping a partial-body animation over a full-body animation. Since additive animations leave the base animation's functionality alone, you can reuse one base to spin up plenty of motion variations. That reuse also brings the perk of cutting your total asset count way down.

Because an additive animation keeps the underlying animation's style intact, it works well for layering poses and animations onto a character's upper body. With additive animations, for example, you can have a character breathe, glance around, flinch, or shift posture. That variety enlivens the animations and heads off what could otherwise be a monotonous look.

There are two routes to creating additive animations:
+ During runtime, reach for the **Blend Two Additive** node together with the **Pose Subtract** node. For more information, see [Blend Two Additive Node](blend-two-additive-node.md) and [Pose Subtract Node](pose-subtract-node.md).
+ At asset processing time, use the **Asset Browser** along with the FBX settings motion additive modifier to turn an existing animation into an additive one. Taking this route lifts the generation of additive animations off runtime processing and boosts runtime performance. The procedure below walks you through it.

**To convert a motion into an additive animation**

1. From Lumberyard Editor, choose **Tools**, **Asset Browser**.

1. In the **Asset Browser**, locate the FBX animation file that you want to convert into an additive animation.

1. Right-click the FBX animation file and choose **Edit Settings**.

1. In the **FBX Settings** dialog box, on the **Motions** tab, click **Add Modifier**, and then choose **Additive Motion**.

1. In the **Motion additive** section, for **Base frame**, specify the number of the frame that contains the reference pose that you want to subtract.

If you're authoring an additive animation for the idle state, for instance, the base frame might be your idle motion's first frame. If you're authoring an additive aim blendspace, the base frame might be the frame holding the center aim.
**Note**
The reference pose you intend to subtract has to live in the FBX file you selected.
