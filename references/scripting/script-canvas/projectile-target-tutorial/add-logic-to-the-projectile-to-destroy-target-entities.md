# Script Canvas Tutorial

<a id="source-step-8-add-logic-to-the-projectile-to-destroy-target-entities"></a>

Now that the **Target** entity exists, give the projectile the logic it needs to wipe out any entity carrying the **Target** tag.

**To add logic to destroy target entities**

1. In the **Script Canvas** editor, open the `projectile.scriptcanvas` file.

1. Add collision nodes as follows:

1. In the **Node Palette**, type **collision** into the search box.

1. Under **Physics**, **Physics Component**, drag **On Collision** out of the **Node Palette** onto the graph. This node carries a special data entry called collision.

1. Add a **Set hit** node as follows:

1. In the bottom-right pane, within the **Variable Manager**, click **Create Variable**. Variables let you hold and update persistent values across your graph.

For more, see [Managing Script Canvas Variables](../managing-script-canvas-variables/adding-and-configuring-variables.md).

1. Choose **Collision**, double-click **Variable 1**, and rename the variable to **hit**.

1. Right-click the **hit** variable and choose **Set hit**.

1. Grab the **Out** pin on **On Collision** and drag it into the **In** pin of the **Set hit** node.

1. Wire the **Collision** pin of **On Collision** into the **Collision** pin of the **Set hit** node.

1. Add tags as follows:

1. In the **Node Palette**, type **CRC32** into the search box.

1. Under **Math**, **CRC32**, drag **Create CRC32** out of the **Node Palette** onto the graph. Tag names are stored as CRC32s by the tag system.

1. Wire the **Out** pin of **Set hit** into the **In** pin of the **Create CRC32** node.

1. On the **Create CRC32** node, put **Target** in **String**.

1. In the **Node Palette**, type **tag** into the search box.

1. Under **Gameplay**, **Tag**, drag **Has Tag** out of the **Node Palette** onto the graph.

1. Wire the **CRC32** pin of **Create CRC32** into the **Tag** pin of the **Has Tag** node.

1. Add a **Get hit** node as follows:

1. In the **Variable Manager**, right-click the **hit** variable and choose **Get hit**.

1. Wire the **entity: EntityID** pin of **Get hit** into the **Source** pin of the **Has Tag** node. That way the **Has Tag** node checks the entity the projectile struck rather than the projectile itself.

1. Wire the **Out** pin of **Create CRC32** into the **In** pin of the **Get hit** node.

1. Wire the **Out** pin of **Get hit** into the **In** pin of the **Has Tag** node.

1. Add the **If** node as follows:

1. In the **Node Palette**, type **if** into the search box.

1. Under **Logic**, drag **If** out of the **Node Palette** onto the graph.

1.  Wire the **Out** pin of **Has Tag** into the **In** pin of the **If** node.

1. Wire the **Result** pin of **Has Tag** into the **Condition** pin of the **If** node.

1. Add a destroy node as follows:

1. In the **Node Palette**, type **destroy** into the search box.

1. Under **Entity**, **Game Entity**, drag **Destroy Game Entity and Descendants** out of the **Node Palette** onto the graph.

1. Wire the **True** pin of **If** into the **In** pin of the **Destroy Game Entity and Descendants** node.

1. Wire the **entity: EntityID** pin of **Get hit** into the **EntityID** pin of the **Destroy Game Entity and Descendants** node.

1. Confirm your `projectile.scriptcanvas` graph matches what's shown below.
**Example**

1. In the **Script Canvas** editor, choose **File**, **Save**, or just press **Ctrl+S**.

1. In Lumberyard Editor, press **Ctrl+G** to switch into game mode and try out your script.

1. To aim and fire at the target, do the following:
   + Press **W** to drive the sphere forward.
   + Press **S** to drive the sphere backward.
   + Press **A** and **D** to slide the sphere sideways.
   + Press the **Spacebar** to launch a projectile straight ahead.

1. Once you've finished testing, press **Esc**.

Prerequisites: [owning section or bus context](prerequisites.md).
