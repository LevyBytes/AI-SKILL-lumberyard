# Creating and Simulating a PhysX Ragdoll: Simulating Your Ragdoll

<a id="source-simulating-your-ragdoll"></a>

With your ragdoll and animation graph built, you can run the ragdoll in game mode within Lumberyard Editor.

**To simulate your ragdoll**

1. Within Lumberyard Editor, right-click the viewport and pick **Create entity**.

1. In the **Entity Inspector**, for **Name**, type **Ragdoll**.

1. Add an **Actor** component:

1. Click **Add Component**, **Actor**.

1. In the **Actor** component, for **Actor asset**, click the browse (**...**) button.

1. Within the **Pick EMotion FX Actor** window, pick the actor you set the ragdoll up on, then click **OK**.

1. Add an **Anim Graph** component:

1. Click **Add Component**, **Anim Graph**.

1. In the **Anim Graph** component, for **Motion set asset**, click the browse (**...**) button.

1. Within the **Pick EMotion FX Motion Set** window, pick your motion set, then click **OK**.

1. In the **Anim Graph** component, for **Anim graph**, click the browse (**...**) button.

1. Within the **Pick EMotion FX Anim Graph** window, pick your animation graph, then click **OK**.

1. Click **Add Component**, **PhysX Ragdoll**.

1. To launch the level and simulate your ragdoll, press **Ctrl+G**.


Prerequisites: [owning Creating and Simulating a PhysX Ragdoll context](setting-up-a-ragdoll.md).
