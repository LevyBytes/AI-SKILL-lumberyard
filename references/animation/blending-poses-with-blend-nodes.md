# Blending Poses with Blend Nodes: Blending Poses with Blend Nodes, Blend Node Attributes, Sync Mode, Event Filter Mode, Extraction Mode, Mask

<a id="source-blending-poses-with-blend-nodes"></a> <a id="source-blending-poses-with-blend-nodes-1"></a> <a id="source-blend-node-attributes"></a> <a id="source-sync-mode"></a> <a id="source-event-filter-mode"></a> <a id="source-extraction-mode"></a> <a id="source-mask"></a>

****

| --- |
| This capability ships as a preview release and may change before it is finalized. |

Inside animation graphs, **Blend** nodes give you a way to fuse a pair of incoming poses into one combined animation.

The **Animation Editor** carries several kinds of blend node, and each one merges poses by its own method:
+ Blend N Node
+ Blend Two Additive Node
+ Pose Subtract Node
+ Blend Two Node
+ Blend Two (Legacy) Node

### Blend Node Attributes

A set of attributes on every blend node governs the different facets of how its two inputs combine. A few blend nodes add attributes of their own, which the documentation for that specific node type covers separately.

### Sync Mode

What the **Sync Mode** attribute picks is the way motion clips get aligned so the footfalls stay locked together.

****

| Attribute | Description |
| --- | --- |
| Disabled | No synchronization happens. |
| Event Track Based | Lines the clips up using sync event tracks. By pairing the sync events, this method makes the matching events on each input fire at the very same moment. |
| Full Clip Based | Lines the clips up by their total duration. Each input moves forward by the same percentage of completion — so when the first input sits at 25% of its length, the second is held at 25% as well. |

### Event Filter Mode

What the **Event Filter Mode** attribute decides is which node's events end up firing.

****

| Attribute | Description |
| --- | --- |
| Leader Node Only | Fires the leader node's events alone. The follower node stays synced to this one. |
| Follower Node Only | Fires the follower node's events alone. The follower keeps in sync with the leader node. |
| Both Nodes | Fires events out of both the leader and the follower nodes. |
| Most Active | Fires events from whichever node is the more active one. A special case meant for additive blends. |

### Extraction Mode

What the **Extraction Mode** attribute manages is the behavior of motion extraction while a blend runs. For instance, inside state-machine transitions you can lean on this node to guarantee that a 180 degree turn finishes.

****

| Attribute | Blend |
| --- | --- |
| Blend | Blends between the source and target. Picking this helps the blend come out cleanly. Take a transition out of idle into a turn: translation and rotation get blended, and part of the turn's rotation can be lost in that blending, so a 180 degree turn might only reach 160 degrees. Choose this setting to force the turn to complete. |
| Target Only | Pulls extraction off the target alone. On an idle-to-turn transition, the translation and rotation come solely from the turn animation. The nodes within the skeleton still blend as usual. This touches only the character's rotation and translation. |
| Source Only | On an idle-to-turn transition, the translation and rotation come solely from the idle pose. The nodes within the skeleton still blend as usual. This touches only the character's rotation and translation. |

### Mask

Reach for **Mask** to pick which skeleton nodes take part in the blend.

**Example**
Your first input pose might be a walking motion and your second a waving motion. Mask the arm, hand, and fingers and turn up that pose's weight, and the arm waves while the body keeps walking. Here, the arm bones blend across from walk into wave.
