# Simplify Node Groups with Hub Nodes: Simplify Node Groups with Hub Nodes

<a id="source-simplify-node-groups-with-hub-nodes"></a> <a id="source-simplify-node-groups-with-hub-nodes-1"></a>

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

A **Hub** node works as a connection point joining groups of nodes within an animation graph. This pass-through node emits, or forwards along, the pose of whichever node fed into it. Hub nodes cut down the complexity of transitions by serving as the central point in a state machine. Wire several nodes to hubs and you can fold together transition lines sharing the same conditions, then arrange the nodes so the resulting state machine stays easy to follow.

**Example**
The following animation graph holds many groups and transitions.

The very same graph, with **Hub** nodes added, simplifies transitions between the groups, which leaves the graph cleaner and easier to read.

**To use Hub nodes in your animation graph**

1. Drop a **Hub** node into an animation graph using one of these approaches:
   + From the **Anim Graph Palette**, choose the **Sources** tab and drag **Hub** onto the graph.
   + In the graph, right-click and pick **Create Node**, **Sources**, **Hub**.

1. Repeat to drop in as many **Hub** nodes as you need.

1. Between the **Hub** nodes, add multiple like nodes — motion nodes or state machines, say — and create transitions.
**Example**

Placing transitions between motions in between two **Hub** nodes simplifies them.

Here, the transition between **attack01** and **Hub0** is a shared one. Take the **Hub0** node away, and you'd then have to add those two conditions off **attack01** onto each of the four transitions leading into the **attack01*** nodes, one by one.

1. For every transition entering a **Hub** node, set its **Transition Time** to `0.0` seconds. That keeps an extra delay from being tacked onto the transition.
