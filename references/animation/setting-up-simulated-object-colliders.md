# Setting Up Simulated Object Colliders

<a id="source-setting-up-simulated-object-colliders-eye-shader-geometrybeam-shader-hair-shader-"></a> <a id="source-overview"></a> <a id="source-setting-up-simulated-object-colliders"></a> <a id="source-setting-up-simulated-object-colliders-1"></a>

The procedure that follows attaches a collider to the spine and to the left arm so the tassel's movement is reined in. With something there to collide against, the tassel won't pass through the actor's body.

**To set up simulated object colliders**

1. In the **Skeleton Outliner**, select the joint or joints to add a simulated object collider to. For this example, use the `C_spine_04_JNT` joint.

1. Right-click what you selected and choose **Simulated object collider**, **Add collider**, **Add capsule**. A shape is generated that marks out the joint's collider area.
**Example**

If a sphere suits your actor better, you can add one of those instead.
Illustration: Add a capsule shape to create a collider area for your skeleton. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-simulated-object-collider.md)).

A simulated object collider [Illustration in the source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-simulated-object-collider.md) icon then shows up beside the joint in the **Skeleton Outliner**.

1. In the **Simulated Object Inspector**, size the capsule so it sits a bit beyond the actor's geometry.

For this example, set the **Height** to `0.344` and the **Radius** to `0.162`.
**Example**

The collider takes the joint's name (`C_spine_04_JNT`) by default.
Illustration: Create a simulated object collider for the spine and make changes, so that it's slightly larger than the actor's shape. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-simulated-object-collider.md)).

1. Carry out **Step 1** again for the `L_arm_JNT` joint. That adds a second simulated object collider, this time on the upper-left arm.

1. Run **Step 2** and **3** again to build a collider for the arm.

1. Size the capsule so it conforms to the arm. For this example, enter these values:
   + **Height** to **0.322**
   + **Radius** to **0.081**
   + **Rotation: X** to **180**
   + **Radius: Y** to **89.99**
   + **Radius: Z** to **180**
**Example**

The collider takes the joint's name (`L_arm_JNT`) by default.
Illustration: Create a simulated object collider for the arm and make changes, so that it's slightly larger than the actor's shape. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-simulated-object-collider.md)).

1. In the **Skeleton Outliner**, select the joints that the simulated object colliders are bound to.
**Tip**
Within the render window, clear the first icon (**Solid**) and pick the second (**Wireframe**) to see the capsule colliders.
**Example**

The colliders render purple in the render window. Deselecting the joint turns the collider gray.

With the simulated objects now on the spine and arm, the next step is to add these colliders to the simulated object.
Illustration: View the capsule colliders that you attached to the joints of the actor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-simulated-object-collider.md)).

1. In the **Simulated Objects** panel, select the simulated object.

1. In the **Simulated Object Inspector**, for **Collides with**, select the available colliders. This lets the simulated object joints (the tassel) collide with the actor's body (the spine and left arm).
**Example**
Illustration: Enable the tassel to collide with the actor's body during an animation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-simulated-object-collider.md)).

1. In the **Actor Manager**, save the actor. You may need to give Asset Processor a moment to finish processing your changes.
