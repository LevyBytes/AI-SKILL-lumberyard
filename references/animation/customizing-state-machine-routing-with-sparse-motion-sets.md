# Customizing State Machine Routing with Sparse Motion Sets

<a id="source-customizing-state-machine-routing-with-sparse-motion-sets"></a> <a id="source-customizing-state-machine-routing-with-sparse-motion-sets-1"></a> <a id="source-sparse-motion-sets"></a> <a id="source-hierarchical-motion-sets-and-overwriting-motion-entries"></a> <a id="source-customizing-state-machines-based-on-motion-sets"></a>

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

You may hit a case where you've got different characters that lack the exact motions of the character you originally built the animation graph for. Rather than duplicating big chunks or authoring brand-new animation graphs per character, you can let all your characters share one animation graph.

Whether transitions and routes into a motion state in a state machine are allowed or denied can hinge on whether the given motion entry exists.

**Topics**
+ Sparse Motion Sets
+ Hierarchical Motion Sets and Overwriting Motion Entries
+ Customizing State Machines Based on Motion Sets

### Sparse Motion Sets

Inside a motion set is a list of motion entries. Every motion entry carries a motion ID that you get to define — for instance, you might name a motion ID *Walk* or *Jump*. The motion entry maps that custom motion ID, such as *Walk*, onto a specific motion file like `/SampleProject/Animations/Human_Walk.motion`.

You add motion entries to a motion set with the **+** icon or the folder icon in the motion set window. The **+** icon spins up a new motion entry where you can set the motion ID, yet leaves it unassigned to any motion file. Clicking the folder icon lets you pick a motion to bring in; from the motion file name, a default motion ID gets generated for you.

A *sparse motion set* is one whose motion entries have no motion file assigned to them.

Pick an unassigned motion entry on a motion state in a state machine, and the motion gains a red border around the node. Should the motion state activate, the character drops to a bind pose. In the example below, the character's animation graph never moves from idle to jump because the **Jump** node draws on a sparse motion set with no motion file assigned. So the character stays put in the **Idle** node.

### Hierarchical Motion Sets and Overwriting Motion Entries

A motion set is allowed to hold child motion sets kept in the same file. Each child motion set inherits all the motion entries from the parent.

In the example below, a hierarchical motion set holds the **Human** motion at the root level. The **Zombie** motion set, a child, inherits from the parent **Human** motion set. The **Zombie** motion set carries no motion entry of its own for `Jump`.

**Example : Hierarchical Motion Set**

**Human (motion set)**
+ + Idle – `GenericIdle.motion`
+ + Walk – `GenericWalk.motion`
+ + Jump – `GenericJump.motion`

**Zombie (motion set)**
  + + Walk – `ZombieWalk.motion`

Since the parent motion set defines the `Jump` motion entry along with a motion file, the child motion set inherits that motion. So when the **Zombie** motion set activates, characters carrying it play the human `Jump` motion.

To keep your zombie characters from jumping, switch off inheritance for that one motion. Within the child motion set, create a new motion entry named `Jump` and flag it as unassigned. That way you override the parent's motion entry, by leaving it unassigned for the child motion set.

**Example : Child Motion Set with Unassigned Jump Motion**

**Human (motion set)**
+ + Idle – `GenericIdle.motion`
+ + Walk – `GenericWalk.motion`
+ + Jump – `GenericJump.motion`

**Zombie (motion set)**
  + + Walk – `ZombieWalk.motion`
  + + Jump – *Unassigned*

The **Zombie** motion set draws the `Idle` motion from the parent motion set, customizes the `Walk` motion, and switches off the `Jump` motion.

With hierarchical motion sets, creating a motion entry and unassigning it is what turns off inheritance from the parent motion set. Outside of hierarchical motion sets, that comes to the same thing as having no motion entry with the given motion ID.

### Customizing State Machines Based on Motion Sets

A single animation graph can be shared among several characters. A pair of characters running off one shared graph can each work with its own motion set. For instance, you might have a human character on the human motion set and a zombie character on the **Zombie** motion set, both drawing from one animation graph.

You can set up the state machine to steer clear of motion states that are unassigned. Here, you'd rather the zombie not move into the **Jump** state, since that motion was left unassigned for the zombie motion set.

**To configure the state machine to avoid motion sets**

1. Within the **Anim Graph**, pick the transition line between your motion nodes. For instance, you might select the transition line between the **Idle** and **Jump** nodes.

1. On the **Attributes** pane, click **Add Condition**, then pick **Motion Condition**.

1. For **Motion**, pick the **Jump** state.

1. For **Test Function**, pick **Is Motion Assigned?**.

Because the **Zombie** motion set has no motion file assigned for `Jump`, the character can't move from the idle to the jump state. The condition's traffic light goes red and blocks the transition. This gives you control over whether a character is allowed to enter a particular motion state.
