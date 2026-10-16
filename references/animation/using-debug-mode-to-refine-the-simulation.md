# Using Debug Mode to Refine the Simulation: Using Debug Mode to Refine the Simulation

<a id="source-using-debug-mode-to-refine-the-simulation"></a> <a id="source-using-debug-mode-to-refine-the-simulation-1"></a>

The steps below walk through using debug mode to polish how the simulated object moves.

**To use debug mode for the simulation**

1. Within the **Anim Graph** panel, hit the play icon to start the anim graph running.
**Example**

Drag the speed slider down to slow the animation. Notice how the tassel passes through the actor's neck and arm.
Illustration: Slow down the animation to see how the simulated object moves with the actor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/refine-simulationg-using-debug-mode.md)).

1. On the **SimulatedObject0** node, click the right-corner box, which switches on debug rendering for that node.
**Example**
Illustration: Enable debug mode for the simulated object in the anim graph. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/refine-simulationg-using-debug-mode.md)).

1. While in debug mode, the following are available to you.

1. Click the [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/refine-simulationg-using-debug-mode.md) icon to hide the simulated object colliders.

1. Click the [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/refine-simulationg-using-debug-mode.md) icon to hide the joint collision radius.
**Example**

While debug mode is on, the render window shows these elements:
   + Simulated object colliders – Whatever colliders the simulated object runs into. They render in light gray.
   + Joint angle limit cones – The simulating joint's angle. These cones render in light pink.
   + Joint collision radius – How large the collision radius is on a joint. The radius renders in dark gray.

Clicking the first icon in the render window toggles the actor geometry off so that only the simulated objects remain visible.
Illustration: Use the render window to preview how the a tassel moves and collides with the joint colliders. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/refine-simulationg-using-debug-mode.md)).

1. Work through the following to correct the simulated object (tassel) movement.

1. Within the **Simulated Object** panel, pick `L_tassle_02_JNT`.

1. Over in the **Simulated Object Inspector**, choose **Pinned**, which anchors the second segment of the tassel so it stays put.

1. Set **Joint angle limit** to **80** so the joint swings more.

1. Within the **Simulated Object** panel, pick `L_tassle_03_JNT`.

1. In the **Simulated Object Inspector**, set **Radius** to **0.065**.

1. Work through the following to correct the simulated joint colliders (the actor's chest and arm).

1. Within the **Skeleton Outliner** panel, pick the `C_spine_04_JNT` you attached the simulated joint collider to.

1. In the **Simulated Object Inspector**, set **Radius** to **0.0.172**.

1. Within the **Skeleton Outliner** panel, pick the `L_arm_JNT` you attached the simulated joint collider to.

1. In the **Simulated Object Inspector**, set **Radius** to **0.0.101**.

1. Once the results look right to you, save the actor.

1. Turn debugging mode off by clicking the upper-right box on the **SimulatedObject0** node a second time.
**Example**

Below is the finished, debugged animation of the actor running. Notice that the tassel stays clear of the actor's body now.
Illustration: View the final animation of the actor and the simulated object. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/refine-simulationg-using-debug-mode.md)).
