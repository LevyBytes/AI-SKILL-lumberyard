# Creating and Simulating a PhysX Ragdoll: Step 3: Create a Joint Limit, Adding Your Ragdoll to an Animation Graph

<a id="source-step-3-create-a-joint-limit"></a> <a id="source-adding-your-ragdoll-to-an-animation-graph"></a>

Joint limits come switched on for every joint in your ragdoll. That lets you edit the joints and make sure each one is configured right.

The image below shows joint limits configured correctly.

**To create a joint limit**

1. Within the **Animation Editor**, in the **OpenGL Render Window**, tune the child local rotation until the red axis runs along the bone.

1. Tune the parent local rotation until the red axis sits inside the swing cone.

1. Tune the twist limit value until the line sits inside the wedge.

### Adding Your Ragdoll to an Animation Graph

Making an animation graph that drives your character's ragdoll simulation comes down to the following:
+ Prepare the actor asset.
+ Adjust the animation graph to enable the ragdoll.
+ Preview

Your character's ragdoll simulation is driven by the animation graph. As soon as your character moves into a blend tree holding a ragdoll node, the ragdoll switches on and simulates in game mode within Lumberyard Editor. Once your character leaves that state, the ragdoll switches off. Inside the Animation Editor the ragdoll node emits a bind pose.

**To create an animation graph to transition from running state to ragdoll state**

1. Within the **Animation Editor**, on the right side of the menu bar, pick **AnimGraph** from the drop-down list. That switches the layout.

1. In the **Anim Graph** pane, click the **+** icon to spin up a new animation graph.

1. Right-click the grid, then pick **Create Node**, **Sources**, **Motion**. As an alternative, from the **Anim Graph Palette**, on the **Sources** tab, drag **Motion** onto the animation graph.

1. Pick the **Motion** node in the animation graph.

1. Over in the **Attributes** pane, work through the following:

1. For **Name**, type a name for your motion — say, **Run**.

1. Click **Select motions**. Within the **Motion Selection** window, pick a motion and then click **OK**.

1. Right-click the grid, then pick **Create Node**, **Sources**, **Blend Tree**. As an alternative, from the **Anim Graph Palette**, on the **Sources** tab, drag **Blend Tree** onto the animation graph.

1. Pick the **Blend Tree** node in the animation graph.

1. Over in the **Attributes** pane, type a name for your blend tree — say, **Ragdoll**.

1. In the animation graph, run a connection from the **Motion** node to the **Blend Tree** node. For instance, connect the **Run** node to the **Ragdoll** node.

1. Double-click the **Blend Tree** node.

1. Right-click the grid, then pick **Create Node**, **Sources**, **Ragdoll**. As an alternative, from the **Anim Graph Palette**, on the **Sources** tab, drag **Ragdoll** onto the animation graph.

1. Run a connection from the **Ragdoll** node's **Output Pose** to the **Final Node** node's **Input Pose**.

1. At the root of the animation graph, pick the transition line running from the **Motion** node into the **Blend Tree** node. For instance, pick the transition line joining the **Run** node to the **Ragdoll** node.

1. Over in the **Attributes** pane, click **Add condition**, then pick **Time Condition**.

1. Under **Time Condition**, set the **Countdown Time**.

1. In the animation graph, click the **Motion** node to get a preview.


Prerequisites: [owning Creating and Simulating a PhysX Ragdoll context](setting-up-a-ragdoll.md).
