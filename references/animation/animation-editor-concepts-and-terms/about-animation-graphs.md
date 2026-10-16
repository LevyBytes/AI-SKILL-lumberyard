# Animation Editor Concepts and Terms: Animation Editor Concepts and Terms, About Animation Graphs

<a id="source-animation-editor-concepts-and-terms"></a> <a id="source-animation-editor-concepts-and-terms-1"></a> <a id="source-about-animation-graphs"></a>

The terms and concepts below appear throughout the **Animation Editor**:

**Topics**
+ [About Animation Graphs](about-animation-graphs.md)
+ [About Parameters](animation-graph-nodes.md)
+ [About Motion Sets](adding-parameters-to-an-animation-graph.md)
+ [About State Machines](adding-parameters-to-an-animation-graph.md)

**Actor**
Any character holding at least one bone counts as an *actor*. The actor is made up of nodes arranged in a hierarchy. Every node carries a transformation (position, rotation, and scale) and may hold a mesh as well.
The instanced copies of an actor go by *actor instances*. A single soldier instanced 100 times, for instance, can populate an army of identical characters. Since each instance animates on its own, every one of them can behave differently. Each actor instance owns its own transformations while inheriting the same hierarchy as the actor it sprang from.
Actor files carry the `.actor` extension (for example, `hero.actor`).

**Motions**
A motion is a single animation clip, such as a walk loop, an idle motion, and the like. Motions hold transformation animation and/or morph target weight animation. One motion can carry animation data for both the skeletal structure and the morph targets.
Motion files carry the `.motion` extension (for example, `Walk.motion`).

**Animation graphs**
The networks that drive animation are termed animation graphs. They hold the state machines, transitions, conditions, blend trees, and additional nodes. Animation graphs are hierarchical.
Animation graph files carry the `.animgraph` extension (for example, `Main.animgraph`).

**Motion sets**
A motion set holds a roster of motions, where every motion gets its own distinct string ID (for example, `walk`, `idle`, and so on). Nodes within an animation graph can call up motions by that string ID.
Motion sets may be nested. A child set can swap in specific motions for a character while still drawing the remaining motions from its parent set.
Motion set files carry the `.motionset` extension (for example, `MainSet.motionset`).

**Motion events**
Marks placed at particular time values inside motion files are termed *motion events* (also called notifiers or notifications). Every motion event carries a type string (for example, "SOUND") together with a parameter string (for example, "Footstep").
A motion event can sit at a single fixed time or across a range. Those holding one time value are *tick events*; those given explicit start and end times are *ranged events*.
You can define event presets, which are ready-made event types that you drag and drop onto the event tracks. An *event track* groups events you can switch on or off together. You might, say, gather every sound effect onto an event track dedicated to sounds.
Motion event data lives in the motion FBX's `.assetinfo` file.

**Synchronization**
To keep a character's motions aligned while they blend, you can apply either *full clip-base sync* or *sync tracks*. When your character runs, for instance, synchronization keeps the right and left feet aligned.
Full clip-based sync warps the motions so the child motion's playback time shifts at a steady rate.
Sync tracks rely on motion events, where each event flags a specific moment (for example, the instants the right and left feet meet the floor). Also known as phase matching, this approach governs the playback speed on the fly.

**Floats**
A float is a number carrying decimals (for example 1.35 or 1.0.). Since Booleans and integers qualify as floats as well, they too can serve as weight float inputs feeding blending nodes. Any time rounding happens to a float, the **Animation Editor** rounds downward without exception — 2.99, for example, drops to 2.

**Time**
Every time value and duration is given in seconds. A transition time, for example, can be set to 0.3 or 300 ms.

### About Animation Graphs

**Contents**
+ [Animation Graph Nodes](animation-graph-nodes.md)

Animation graphs lay out the animation behavior for your game characters. They enumerate the states a character can occupy and spell out the transitions among those states. Every transition can carry a set of conditions that capture the logic governing the transitions.

An animation graph is built from nodes plus the connections joining them. Those connections describe how data flows between nodes or how transitions fire from one node to another.

Two principal node types make up an animation graph:
+ State machines
+ Blend trees

Since animation graphs are hierarchical, you can nest nodes within nodes. Picture one state machine nested inside another, both sitting within a blend tree that itself holds a further blend tree and state machine, and so on down the line. There's no cap on the number of hierarchy levels, though as a best practice you should keep your hierarchy to 20 levels or fewer.

Every animation graph carries a single root node, and that root is a state machine. This root is the default one and can't be removed. The simplest animation graph might hold one state inside this root state machine. That single state could be a motion node, for instance, which emits a pose applied to the character, such as an idle motion.

A motion set has to exist before you can begin adding nodes to an animation graph. With a motion set in place, you can build an animation graph and then bind the motion sets to it through the **Resource Management** pane in the **Anim Graph** window.
