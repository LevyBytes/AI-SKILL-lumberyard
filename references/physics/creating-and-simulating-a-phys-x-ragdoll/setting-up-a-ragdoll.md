# Creating and Simulating a PhysX Ragdoll

<a id="source-creating-and-simulating-a-physx-ragdoll"></a> <a id="source-creating-and-simulating-a-physx-ragdoll-1"></a> <a id="source-setting-up-a-ragdoll"></a> <a id="source-step-1-define-joints-for-the-ragdoll"></a> <a id="source-step-2-add-ragdoll-colliders"></a>

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

Within the animation system, a ragdoll is a character's physical stand-in that you can drive to play out behaviors such as hit reactions and character death. That physical stand-in is a hierarchy of simple-shaped rigid bodies tied together by joints. Lifelike behaviors come from the animation system and the PhysX system cooperating: you author the ragdoll setup in the animation system, while PhysX takes charge of how a character moves in response to environmental interactions and outside forces. As an example, you can rig your ragdoll so the character spins as it drops when force is applied around the character's outer shoulder.

To put the **[PhysX Ragdoll](../phys-x-ragdoll.md)** to work, attach it to an entity inside Lumberyard Editor. From there, the procedures below walk you through creating and controlling the ragdoll's physical stand-in.

**Important**
You can let the ragdoll interact physically with the terrain. For that, add a **[PhysX Terrain](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-terrain.md)** component onto an entity in the level.
For now the **PhysX Character Controller** component doesn't work alongside the **PhysX Ragdoll** component.

By the end of this topic you'll know how to do the following:
+ Set up a ragdoll.
+ Add the ragdoll to an animation graph.
+ Simulate a ragdoll in Lumberyard Editor.

### Setting Up a Ragdoll

Setting up a ragdoll comes down to the following:
+ Define joints for the ragdoll.
+ Add ragdoll colliders.
+ Create joint limits.

On top of that, your actor has to carry a motion extraction node that serves as a root node. Your ragdoll has to carry a root node that's a direct parent of the motion extraction node. Take the Rin character: its motion extraction node is `root`, and the ragdoll root node it relies on is `'C_pelvis_JNT`, which sits as a child of `root`.

### Step 1: Define Joints for the Ragdoll

Run through the following to pick the joints for your ragdoll.

**To select joints for the ragdoll**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, on the right side of the menu bar, pick **Physics** from the drop-down list. That switches the layout.

1. Pick **File**, **Open Actor** and select your actor.

1. Inside the **Skeleton Outliner**, multi-select whichever joints you want in your ragdoll.

1. Right-click one of the selected joints, then pick **Ragdoll**, **Add to ragdoll**.
**Note**
Joints can be added to the ragdoll whenever you like.

1. Click the filter icon beside the search text box, and pick **Ragdoll joints and colliders**. That narrows the view to just the joints in the ragdoll instead of the whole animation skeleton.

Icons in the **Skeleton Outliner** signal that:
   + A joint is part of the ragdoll
   + A joint holds ragdoll colliders
   + A joint holds hit detection colliders

1. Inside the **OpenGL Render window**, the render options let you show or hide the ragdoll colliders (drawn in orange), ragdoll joint limits, and the hit detection colliders (drawn in blue).
**Note**
When your ragdoll colliders and hit detection colliders match in size, you might have to hide whichever colliders you aren't working on.

1. On the **Ragdoll** tab, you can review and edit the ragdoll properties for the selected joint — for instance the rigid body mass, sleeping threshold, and colliders.

### Step 2: Add Ragdoll Colliders

Between joints that sit next to each other in the skeleton, the ragdoll suppresses collisions on its own. So adjacent colliders are free to overlap, but a pair of colliders that aren't adjacent shouldn't intersect. Should that pair intersect, they'll collide once the ragdoll is simulated.

In the example below, the collider for the second spine joint (highlighted) is allowed to intersect the first or third spine joint. The first and third spine joints, by contrast, shouldn't intersect.

**To add a ragdoll collider**

1. Within the **Animation Editor**, on the **Ragdoll** tab, click **Add ragdoll collider**, then pick **Add box**, **Add capsule**, or **Add sphere**.

1. On the **Ragdoll** tab, work through the following in the collider properties:

1. Set the **Offset** and **Rotation** to nudge the collider into the right spot. The **Offset** and **Rotation** are measured relative to the joint transform.

1. Resize the collider by adjusting its dimensions (for a **Capsule**, for example, set the **Height** and **Radius**).

1. Pick **File**, **Save Selected Actors**. That writes the ragdoll data into the character's `.assetinfo` file. From there the Asset Processor bakes the ragdoll data into the `.actor` file.
