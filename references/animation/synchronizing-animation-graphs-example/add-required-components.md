# Synchronizing Animation Graphs Example

<a id="source-synchronizing-animation-graphs-example"></a> <a id="source-synchronizing-animation-graphs-example-1"></a> <a id="source-1-add-required-components"></a> <a id="source-robot-entity-components"></a> <a id="source-gun-entity-components"></a> <a id="source-2-create-a-motion-set-and-animation-graphs"></a>

Synchronized animation graphs let you coordinate animation across actors. One actor's animation, for example, might set off an animation in a second actor. A single animation graph can serve as the primary graph with several secondary graphs hanging off it. By the same token, one animation graph can be at once a secondary graph for one graph and a primary graph for another.

This topic lays out the principal steps for bringing a pair of animation graphs into sync:

1. Attach the necessary components, the Anim Graph component among them, to whichever entities you're synchronizing.

1. Through Animation Editor, build a motion set plus one or more animation graphs.

1. Give the secondary graph a parameter for catching the change event coming from the primary graph.

1. Give the primary graph a parameter of its own.

1. Drop a servant parameter action onto the primary graph to push change events out to the secondary graph.

1. Tie the graphs together using Lumberyard's [Event Bus (EBus)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md) system along with Lua script.

**Note**
For more on synchronizing animation among separate clients over the network, see [Synchronizing Animations Across a Network](../../networking/synchronizing-animations-across-a-network/adding-animation-synchronization-to-an-entity.md).

An example here demonstrates this graph synchronization using a pair of actors: a robot ("Jack") and a gun. With sync mode on, pressing the keyboard to fire makes the robot perform a firing motion while the gun fires. With sync mode off, the robot still performs the firing motion, but the gun stays silent.

`Illustration: The example game scene. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-1.png)`

The robot runs a `syncFeature_Jack` animation graph while the gun runs a `syncFeature_Gun` graph. Here the robot graph is the primary and the gun graph is the secondary.

While sync mode is on, the gun fires in time with the robot. As the robot fires, the primary graph's `shoot` parameter state is picked up by the secondary graph's `gunTrigger` parameter. That secondary graph, bound to the gun, catches the change event for the parameter and discharges the weapon.

### 1. Add Required Components

To begin, attach the necessary components to the entities you want synchronized. The robot and gun components the example's entities rely on are detailed in the sections below.

### Robot Entity Components

These components belong to the robot entity:
+ **Transform**
+ **Actor**
+ **Anim Graph**
+ **Input**
+ **Lua Script**

The image below shows how the robot entity's components are configured in the Entity Inspector.

`Illustration: The components for the robot entity. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-robot-components.png)`

### Gun Entity Components

These components belong to the gun entity:
+ **Transform**
+ **Actor**
+ **Lua Script**
+ **Anim Graph**
+ **Input**

The image below shows how the gun entity's components are configured in the Entity Inspector.

`Illustration: The components for the gun entity in Entity Inspector. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-gun-components.png)`

### 2. Create a Motion Set and Animation Graphs

Once your entities and components are in place, build a motion set together with two animation graphs. The motion set supplies the motions your graphs draw on, while the pair of secondary and primary graphs handle animating the entities and keeping them in sync.

**To create a motion set and two animation graphs**

1. Create a motion set. For information about creating a motion set, see [Getting Started with the Animation Editor](../getting-started-with-the-animation-editor/creating-a-motion-set.md). This example's **MotionSet0** contains the motions `gunshootanimation`, `jack_shoot`, and `jack_idle`.
`Illustration: Example motion set. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-2.png)`

1. Create a secondary animation graph. For information about creating a secondary animation graph, see [Getting Started with the Animation Editor](../getting-started-with-the-animation-editor/creating-a-motion-set.md). The primary graph is what governs the behavior of whatever entities a secondary graph drives.

In this walkthrough, the `syncFeature_Gun` secondary graph carries a **BindPose0** node alongside a **Motion0** node. The `gunshootanimation` motion sits inside that **Motion0** node.
`Illustration: Motion node with associated animation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-3.png)`

1. Create a primary graph. From the primary graph, control events travel outward to the secondary graph.

Here the `syncFeature_Jack` primary animation graph carries a **Motion1** node and a **Motion0** node. The `jack_idle` motion sits in the **Motion1** node, and the `jack_shoot` motion sits in the **Motion0** node.
`Illustration: Motion node with associated idle motion. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-4.png)`
`Illustration: Motion node with associated animation. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/char-animation-editor-sync-graph.md)).(char-animation-editor-sync-graph-5.png)`
