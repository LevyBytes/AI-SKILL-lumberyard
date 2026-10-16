# Add Cloth Colliders to actors: Add Cloth Colliders to actors, Add Cloth Colliders to an actor

<a id="source-add-cloth-colliders-to-actors"></a> <a id="source-add-cloth-colliders-to-actors-1"></a> <a id="source-add-cloth-colliders-to-an-actor"></a>

****

| --- |
| This feature is in preview release and is subject to change.  |

Driving cloth simulation on actors brings extra realism and life to all of their motion, and bringing in cloth colliders amplifies that result considerably. Cloth colliders keep the cloth from passing through an actor's meshes. Enabling the NVIDIA Cloth Gem is a prerequisite for adding them.

For more information, see the [NVIDIA Cloth Gem documentation](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-cloth.md).

### Add Cloth Colliders to an actor

1. In Lumberyard Editor, choose **Tools**, **Animation Editor**.

1. Inside the **Animation Editor**, at the right end of the menu bar, pick **Physics** from the drop-down list, which switches the layout.

1. Choose **File**, **Open Actor**, and select your actor.

1. Within the **Skeleton Outliner**, pick the joint you intend to attach the cloth collider to.

1. Right-click that selected joint, then choose **Cloth**, **Add collider**. Colliders you can add include capsules or spheres. They may also be copied across from Hit Detection, Ragdolls or Simulated Objects.
`Illustration: Add cloth collider to character. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char_animation_add_cloth_colliders.md)).(ui-cloth-add-collider-1.23.png)`

1. The **Cloth Colliders** tab lists out the cloth colliders attached to the selected joint.

1. Tune the dimensions, offset, and rotation of the cloth colliders.
`Illustration: Adjust cloth collider added to character. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char_animation_add_cloth_colliders.md)).(ui-cloth-adjust-collider-1.23.png)`

1. Choose **File**, **Save Selected Actors**.
