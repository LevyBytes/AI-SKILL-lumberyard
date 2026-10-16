# Script Canvas Tutorial

<a id="source-step-2-create-a-script-to-propel-the-projectile-forward"></a> <a id="source-step-3-save-the-projectile-entity-as-a-slice"></a>

With the projectile in place, write a script that launches it forward the moment it spawns.

**To create a projectile script**

1. In the **Script Canvas** editor, open `projectile.scriptcanvas` if it didn't stay open from [Step 1: Set Up a Projectile Entity](prerequisites.md).

1. In the **Node Palette**, type **start** into the search box.

1. From **Utilities**, drag **On Graph Start** out of the **Node Palette** onto the graph. This event node fires only on the first tick after the entity comes up.

1. In the **Node Palette**, type **Get Forward**.

1.  Under **Entity**, **Transform**, drag the **Get Forward** node onto the graph.

1. Wire the **Out** pin of **On Graph Start** into the **In** pin of the **Get Forward** node.

1. On the **Get Forward** node, put **200** in **Scale**.

1. In the **Node Palette**, type **Set Velocity** and drag that node onto the graph.

1. Wire the **Out** pin of **Get Forward** into the **In** pin of the **Set Velocity** node.

1. Wire the **Forward** pin of **Get Forward** into the **Velocity** pin of the **Set Velocity** node.

1. Give the projectile a lifetime as follows:

1. In the **Node Palette**, type **delay** into the search box.

1. From **Timing**, drag **Delay** out of the **Node Palette** onto the graph.

1. Wire the **Out** pin of **On Graph Start** into the **In** pin of the **Delay** node.

1. On the **Delay** node, put **1.0** in **Time**.

1. Now destroy the projectile once that time elapses:

1. In the **Node Palette**, type **destroy** into the search box.

1. Under **Entity**, **Game Entity**, drag **Destroy Game Entity and Descendants** out of the **Node Palette** onto the graph.

1. Wire the **Out** pin of **Delay** into the **In** pin of the **Destroy Game Entity and Descendants** node.

1. Confirm your `projectile.scriptcanvas` graph matches what's shown below.
**Example**

1. In the **Script Canvas** editor, choose **File**, **Save**, or just press **Ctrl+S**.

### Step 3: Save the Projectile Entity as a Slice

Having written the projectile script, you can now store the projectile entity as a slice.

**To save the projectile entity as a slice**

1. In Lumberyard Editor's **Entity Outliner**, right-click **Projectile** and choose **Create slice**.

1. In the **Save As** dialog box, set **File name** to **projectile**, then click **Save**.

1. To let the projectile spawn, do the following:

1. In the **Asset Browser**, browse to the `projectile.slice` file you just made.

1. Right-click `projectile.slice` and choose **Set Dynamic Slice**. Scripts running on a dynamic slice correctly remap source entity assignments onto whichever entity the graph runs on.

1. Back in the **Entity Outliner**, right-click **Projectile** and click **Delete**. Since your player script will spawn the projectile entity dynamically, the entity no longer needs to sit in the scene.


Prerequisites: [owning section or bus context](prerequisites.md).
