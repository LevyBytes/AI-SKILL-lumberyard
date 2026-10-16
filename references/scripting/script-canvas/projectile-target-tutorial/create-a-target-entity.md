# Script Canvas Tutorial: Shooting a Target by Spawning Entities and Detecting Collisions: Step 7: Create a Target Entity

<a id="source-step-7-create-a-target-entity"></a>

With the **Player** entity now firing projectiles, add a **Target** entity for it to knock out.

**To create a target entity**

1. In Lumberyard Editor, make an entity: right-click the **Perspective** viewport near your controllable sphere and choose **Create entity**.

1. In the **Entity Inspector**, set **Name** to **Target**.

1. Click **Add Component**, then pick the **Mesh** component.

1. On the **Mesh** component, beside **Mesh asset**, click the browse (**...**) button, choose the `\SamplesProject\Objects\default`\`primitive_cylinder.cgf` file, and click **OK**.

1. Click **Add Component** and pick each of these:
   + **Static Physics**
   + **Mesh Collider**
   + **Tag**

1. On the **Tag** component, click **+** to add a tag and, for **[0]**, type **Target**.

1. Confirm your **Target** entity matches what's shown below.
**Example**


Prerequisites: [owning section or bus context](prerequisites.md).
