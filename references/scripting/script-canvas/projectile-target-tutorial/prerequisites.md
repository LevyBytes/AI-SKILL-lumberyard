# Script Canvas Tutorial

<a id="source-script-canvas-tutorial-shooting-a-target-by-spawning-entities-and-detecting-collisions"></a> <a id="source-script-canvas-tutorial-shooting-a-target-by-spawning-entities-and-detecting-collisions-1"></a> <a id="source-prerequisites"></a> <a id="source-step-1-set-up-a-projectile-entity"></a>

Picking up where the prior two tutorials left off, this one has you build a sphere you can steer that fires projectiles at a target.

**Example**

A few separate tasks are involved:
+ Spawn entities
+ Add scripts that run on the spawned entities
+ Set up collision
+ Add tag filtering

### Prerequisites
+ Finish the [Script Canvas Tutorial: Creating a Controllable Entity](../script-canvas-tutorial-creating-a-controllable-entity/prerequisites.md) and [Script Canvas Tutorial: Opening and Closing a Door with Trigger Areas and Variables](../door-trigger-tutorial/prerequisites.md).

**Topics**
+ [Prerequisites](prerequisites.md#source-prerequisites)
+ [Step 1: Set Up a Projectile Entity](prerequisites.md)
+ [Step 2: Create a Script to Propel the Projectile Forward](create-a-script-to-propel-the-projectile-forward.md)
+ [Step 3: Save the Projectile Entity as a Slice](create-a-script-to-propel-the-projectile-forward.md)
+ [Step 4: Set Up the Player Entity to Spawn the Slice](set-up-the-player-entity-to-spawn-the-slice.md)
+ [Step 5: Set Up the Input Binding for the Projectile](set-up-the-player-entity-to-spawn-the-slice.md)
+ [Step 6: Add Logic to the Player Script to Spawn the Projectile](add-logic-to-the-player-script-to-spawn-the-projectile.md)
+ [Step 7: Create a Target Entity](create-a-target-entity.md)
+ [Step 8: Add Logic to the Projectile to Destroy Target Entities](add-logic-to-the-projectile-to-destroy-target-entities.md)

### Step 1: Set Up a Projectile Entity

Build a projectile entity by creating an entity and giving it the **[Mesh](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md)**, **[Rigid Body]** component, **[Mesh Collider]**, and **[Script Canvas](../script-canvas.md)** components.

**To create a projectile entity**

1. In Lumberyard Editor, right-click the **Perspective** viewport near your sphere and choose **Create entity**.

1. Over in the **Entity Inspector**, do the following:

1. Set **Name** to **Projectile**.

1. Within the **Transform** component, under **Scale**, put **X** at **0.25**, **Y** at **0.25**, and **Z** at **0.25**.

1. Click **Add Component**, then pick the **Mesh** component.

1. Within the **Mesh** component, beside **Mesh asset**, click the browse (**...**) button, choose the `\SamplesProject\Objects\default\primitive_sphere.cgf` file, and click **OK**.

1. Back in the **Entity Inspector**, click **Add Component** and pick each of these:
   +  **Rigid Body Physics**
   + **Mesh Collider**
   + **Script Canvas**

1. In Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. From the **Script Canvas** editor, choose **File**, **New Script**.

1. Once the graph has loaded, choose **File**, **Save As**.

1. In the **Save As** dialog box, set **File name** to **projectile**, then click **Save**.

1. Within the **Script Canvas** component, beside **Script Canvas Asset**, click the browse (**...**) button, choose the `projectile.scriptcanvas` file, and click **OK**.

1. Confirm the **Projectile** entity matches what's shown below.
**Example**
