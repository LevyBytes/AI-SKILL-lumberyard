# Controller Nodes: Controller Nodes, Get Transform, Set Transform

<a id="source-controller-nodes"></a> <a id="source-controller-nodes-1"></a> <a id="source-get-transform"></a> <a id="source-set-transform"></a>

The controller nodes below are the ones available in the **Animation Editor**.

**Topics**
+ Get Transform
+ Set Transform

### Get Transform

What the **Get Transform** node does is pull the transform data off a joint of your choosing. That transform takes in translation (position), rotation, and scale. Turn to this node when you want to return the transform for your animations.

**To create a Get Transform node**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, on the **Anim Graph** tab, either open an animation graph you already have or click the **+** icon to spin up a fresh one.

1. Right-click the graph, then pick **Create Node**, **Sources**, **Blend Tree**.

1. Double-click the **Blend Tree** node, right-click the graph, then pick **Create Node**, **Controllers**, **Get Transform**.

Your graph now shows the **Get Transform** node.

1. To pull the transform off a specific animation, right-click the graph and pick **Create Node**, **Sources**, **Motion**.

1. Run a connection from the **Motion** node's **Output Pose** to the **Get Transform** node's **Input Pose**.

1. With the **Get Transform** node, on the **Attributes** tab, click **Select node**. Doing so picks the joint you want the transform pulled from.

1. Inside the **Node Selection Window**, pick your preferred joint and click **OK**.

For **Output Translation** (position), **Output Rotation**, and **Output Scale**, the **Get Transform** node emits the vector (x, y, z).

1. Over in the right pane, on the **Attributes** tab, set the **Transform Space**. The options are the following.
****

### Set Transform

What the **Set Transform** node does is set the transform onto a selected joint, taking in translation (position), rotation, and scale.

**To create a Set Transform node**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Within the **Animation Editor**, on the **Anim Graph** tab, either open an animation graph you already have or click the **+** icon to spin up a fresh one.

1. Right-click the graph, then pick **Create Node**, **Sources**, **Blend Tree**.

1. Double-click the **Blend Tree** node, right-click the graph, then pick **Create Node**, **Controllers**, **Set Transform**.

For its inputs the **Set Transform** node takes **Input Pose**, **Translation** (position), **Rotation**, and **Scale**, and then it emits **Output Pose** for the selected nodes (joints).

1. With the **Set Transform** node, on the **Attributes** tab, click **Select joint**. Doing so designates the joint you want the transform set from.

1. Pick your preferred joint and click **OK**. For **Output Pose**, the **Set Transform** node emits the vector (x, y, z).

1. Over in the right pane, on the **Attributes** tab, set the **Transform space**. The options are the following.
****
