# Setting Up the Simulated Object Anim Graph Node: Setting Up the Simulated Object Anim Graph Node

<a id="source-setting-up-the-simulated-object-anim-graph-node"></a> <a id="source-setting-up-the-simulated-object-anim-graph-node-1"></a>

With the simulated object in place, build an anim graph so you can watch the simulation. Doing so lets you see how the tassel reacts relative to the actor's main movement.

**To set up an anim graph node for the simulated object**

1. In the **Anim Graph** panel, click the **+** icon to create an anim graph.

1. Right-click the graph and choose **Create Node**, **Sources**, **Blend Tree**.
**Example**
Illustration: Create a blend tree node for your anim graph for the simulated object. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-simulated-object-anim-graph-node.md)).

1. Open the **BlendTree0** node with a double-click, then right-click the anim graph grid and choose **Create Node**, **Physics**, **Simulated Object**.
**Example**
Illustration: Create a simulated object node in the BlendTree0 node. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-simulated-object-anim-graph-node.md)).

1. Connect the **Pose** output of the **SimulatedObject0** node to the **Input Pose** of the **FinalNode0** node.

1. Right-click the anim graph and choose **Create Node**, **Sources**, **Motion**.

1. Connect the **Output Pose** of the **Motion0** node to the **Pose** input of the **Simulated Object0** node.
**Example**

The result should resemble the following.
Illustration: Create an anim graph for the simulated object. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-simulated-object-anim-graph-node.md)).

1. With the **Motion0** node selected, go to the **Attributes** panel and click the **+** icon to attach a motion to it.

1. In the **Motion Selection Window**, pick a motion such as the `run`, then click **OK**.

1. Save the anim graph under a name like `simulatedobjects.animgraph`.

1. With the **SimulatedObject0** node selected, head to the **Attributes** panel and click **Select simulated objects**.
**Example**
Illustration: Select a simulated object for the anim graph. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-simulated-object-anim-graph-node.md)).

1. From the dialog box, pick the simulated object.
**Example**
Illustration: Select the simulated object that you created. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-simulated-object-anim-graph-node.md)).

1. Save the anim graph.
**Example**

Over in the **Anim Graph** panel, click the play icon to run the anim graph. Because the colliders you gave each joint don't yet collide with anything else, the tassel passes straight through the actor's arm and chest.

The next procedure has you build another collider bound to the actor's skeleton, which stops the tassel from slipping into the actor's body.
Illustration: Animate the actor and the simulated object. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/set-up-simulated-object-anim-graph-node.md)).
