# Adding And Removing Animation Keys On Tracks, Actions, Anim Graph Interface, Blend N Node ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Adding and Removing Animation Keys on Tracks; Actions; Anim Graph Interface; Blend N Node; Blend Two Node; Blend Two Additive Node; Blend Two \(Legacy\) Node; Blending Poses with Blend Nodes; Pose Subtract Node.

## Adding and Removing Animation Keys on Tracks

### Adding and Removing Animation Keys on Tracks

A keyframe goes onto a timeline track through any one of these methods:

**Double-click the track**
This is the speediest way to drop an animation key onto a track. The key lands precisely where your pointer is, capturing the data at that exact timeline spot.

**Add Keys**
On the **Keys** toolbar, hit the **Add Keys** icon ![[Add Keys button]](images/cinematics/cinematic-add-keys-track-view-editor.png), then click within the timeline. It's the handy choice when many keys have to go down. To exit, pick the move, scale, or slide icon ![[Move, scale, and slide buttons]](images/cinematics/cinematics-move-scale-slide-keys-icon-track-view-editor.png).

**Record Mode**
On the **Play** toolbar, click the **Record Mode** icon ![[Record button]](images/cinematics/cinematics-record-icon-track-view-editor.png), then go ahead and edit your components directly.
Once record mode is on, any component entity that belongs to the sequence is yours to update in the viewport. Animation keys drop onto the right node tracks automatically, anchored to wherever the timeline playhead currently rests.
For instance, assign the **Transform** component a fresh value at three seconds and that change's key turns up in the timeline.
Want an animation that unfolds over time? Slide the playhead to assorted points along the timeline first. Skip that and each edit to the level's component entities just overwrites whatever keys already sit at the playhead's position.
To finish recording, click the **Record Mode** icon once more.
For more information, see [Using Record Mode](cinematics-using-record-mode.md).

Keys come off one by one, or you can click and drag a marquee to grab several at once.

**To delete keys from your timeline**

1. In the timeline, select a key.

1. Do one of the following:
   + Right-click the key and choose **Delete**.
   + Press **Delete** on your keyboard.
   + In the **Keys** toolbar, click the **Delete Keys** icon ![[Delete keys button]](images/cinematics/cinematics-delete-keys-icon-track-view-editor.png).

## Actions

### Actions

Actions let you fire off parameter value changes the moment an animation graph state or transition reaches a given state.

You can set the **Parameter Action** on the following:

**State**

**Set actions to trigger upon:**
+ Entering a state – Fires once the state finishes blending into the node and is past its transition
+ Exiting a state – Fires once the state finishes blending out of the node and that node goes inactive

**Transition**

**Set actions to trigger upon:**
+ Entering a transition – Fires the moment a transition gets under way
+ Exiting a state – Fires once a transition has wholly blended into the target state

### Adding Actions to a State

Attach an action to a state when you're after a parameter value change that fires once the state has either finished blending into the node or finished blending out of it.

**To add an action to a state**

1. In the **Animation Editor**, open or create an animation graph.

1. Select a node.

1. On the **Attributes** panel, click **Add action**, then **Parameter Action**.

1. On the **Attributes** panel, under **Parameter Action**, pick a **Trigger Mode**. Your options are one of the following:
   + **On Enter** – Runs a **State** action once the state has finished blending into the node and is past its transition
   + **On Exit** – Runs a **State** action once the state has finished blending out of the node and that node goes inactive
![[For the Trigger Mode, select On Enter or On Exit.]](images/actor-animation/char-animation-editor-actions-triggermode.png)

1. Choose **Select parameter** and pick your preferred parameter.

The name of the parameter you chose takes the place of the text in the **Select parameter** box.
![[Choose Select parameter and select a parameter. The parameter name replaces the text in the Select parameter box.]](images/actor-animation/char-animation-editor-actions-selectaction.png)

1. To switch the action on, set the **Trigger Value** to `1`.

### Adding Actions to a Transition

Attach an action to a transition when you're after a parameter value change that fires either as the transition gets going or once it has wholly blended into the target state.

**To add an action to a transition**

1. In the **Animation Editor**, open or create an animation graph.

1. Select a transition.
![[Select a transition.]](images/actor-animation/char-animation-editor-actions-transition.png)

1. On the **Attributes** panel, click **Add action**, then **Parameter Action**.
![[To add a Parameter Action, click Add action and then Parameter Action.]](images/actor-animation/char-animation-editor-actions-addaction-transition.png)

These options drive the change on a follower graph, but each feeds the follower graph's parameter differently:
   + **Follower Parameter Action** – Supplies a constant value
   + **Symbolic Follower Parameter Action** – Supplies a value the user picks

1. On the **Attributes** panel, under **Parameter Action**, pick a **Trigger Mode**. Your options are one of the following:
   + **On Enter** – Runs the action the moment a transition gets under way
   + **On Exit** – Runs the action once a transition has wholly blended into the target state
![[For the Trigger Mode, select On Enter or On Exit.]](images/actor-animation/char-animation-editor-actions-triggermode.png)

1. Choose **Select parameter** and pick your preferred parameter.

The name of the parameter you chose takes the place of the text in the **Select parameter** box.
![[Choose Select parameter and select a parameter. The parameter name replaces the text in the Select parameter box.]](images/actor-animation/char-animation-editor-actions-selectaction.png)

1. To switch the action on, set the **Trigger Value** to `1`.
**Note**
Set a trigger on a transition and a square appears on the transition line, standing in for the action.

![[Visual representation of an action set on a transition.]](images/actor-animation/char-animation-editor-actions-square.png)

## Anim Graph Interface

### Anim Graph Interface

Use the animation graph to build nodes and assign the parameter and values that each node carries.

![[Animation graph user interface for the Animation Editor.]](images/actor-animation/animation-editor-animation-graph-user-interface.png)

On the animation graph, here's what you can do:

1. From the menu bar, you can do the following:
   + Open and save your animation graphs.
   + Select and deselect nodes.
   + Change the layout view of the editor.
   + Display or hide windows for animation graph.

1. In the grid, create nodes and join them with connectors.

## Blend N Node

### Blend N Node

Up to ten inputs feed the **Blend N** node, and its **Weight** parameter settles which of those inputs come into play and how heavily. Any type of parameter is fair game for the **Weight** input of a **Blend N** node.

![[The Blend N node properties.]](images/actor-animation/animation-editor-blending-blendn.png)

**To use the **Blend N** node**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Create a [blend tree](animation-editor-creating-blend-trees.md).

1. Open the blend tree node you just made by double-clicking it.

1. Open the **Anim Graph Palette** tab, then pick the **Blending** tab.

1. Drag the **Blend N** node onto the animation graph.
![[On the Anim Graph Palette tab, select the Blending tab, and then drag Blend N into the animation graph.]](images/actor-animation/animation-editor-blending-blendn-select.png)

1. Connect nodes to the following inputs and output:
   + **Pose 0 to 9** – Pose inputs. Connect one or more inputs.
   + **Weight** – Input that determines which pose inputs to use and their weights.
   + **Output Pose** – Result of the blended poses.
![[Blend N node on the animation graph with inputs and outputs exposed.]](images/actor-animation/animation-editor-blending-blendn-inoutputs.png)

1. Select the **Blend N** node.

1. For each pose, enter the **Max weight trigger** in ascending order.
**Example**

With three poses, your values have to climb. Give the lowest value to the first pose and the highest to the last.
![[Example of ascending order for Max weight trigger values.]](images/actor-animation/animation-editor-blending-blendn-example.png)

Enter a series of values in an invalid order and the value box turns red and shows a warning.

![[Example of ascending order for Max weight trigger values.]](images/actor-animation/animation-editor-blending-blendn-error.png)

The **Evenly Distribute** feature can work out an even spread of weights for you automatically.

**To distribute weights using the **Evenly Distribute** feature**

1. In the first input's **Max weight trigger**, enter the lowest value.

1. In the last input's **Max weight trigger**, enter the highest value.

1. Click **Evenly Distribute**. This function calculates and evenly spaces the values.
**Example**

Say you have four inputs. With the lowest set to `0.0` and the highest set to `1.0`, one click of **Evenly Distribute** evenly spreads the two middle values between `0` and `1` for you. You'd wind up with `0.0`,` 0.33`, `0.66`, and `1.0`.

Where the **Weight** parameter's value sits against the **Max weight trigger** values is what settles which inputs get blended. Naturally, that **Weight** value comes to rest below the lowest **Max weight trigger** value, between two of them, or above the highest. Below the lowest, that single pose alone drives the calculation. Above the highest, once more only that one pose is used. Between two, both of those poses come into play.

**Example**
Suppose input ports **Pose 5**, **Pose 7**, and **Pose 9** are wired up, their **Max weight trigger** values being `-2.0`, `4.0`, and `8.0`. An input value of -2.0 or lower draws only on port **Pose 5** for the output pose. An input landing between -2.0 and 4.0 pulls in both port **Pose 5** and port **Pose 7**. And a weight above `8.0` falls to port **Pose 9** alone.

For a pair, how the weight splits hinges on where between the two pose values the **Weight** parameter lands. The node gauges the respective distances and apportions weight from that position.

**Example**
Suppose the **Weight** input reads `0.0`, with **Pose 5** at `-1.0` and **Pose 7** at `3.0` — a span of 4.0. Since `0.0` sits at the 25% mark between `-1.0` and `3.0`, **Pose 5** picks up a weight of `0.25`, and the leftover `0.75` goes to **Pose 7**.

## Blend Two Node

### Blend Two Node

**Blend Two** mixes two input poses according to a weight value. As one example, the **Blend Two** node can ease smoothly from a walk into a run as the character's speed shifts.

Aside from leaving out **Additive Blend** mode, the **Blend Two** node closely resembles the **Blend Two Additive** node.

**To use the **Blend Two** node**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Create a [blend tree](animation-editor-creating-blend-trees.md).

1. Open the blend tree node you just made by double-clicking it.

1. Open the **Anim Graph Palette** tab, then pick the **Blending** tab.

1. Drag the **Blend Two** node onto the animation graph.
![[On the Anim Graph Palette tab, select the Blending tab, and then drag Blend Two into the animation graph.]](images/actor-animation/char-animation-editor-blendposes-animgraphpalette-blendtwo.png)

1.
![[Blend Two node on the animation graph with inputs and outputs exposed.]](images/actor-animation/char-animation-editor-blendposes-inoutputs-blendtwo.png)

Connect nodes to the following inputs and output:
   + **Pose 1** – The first pose.
   + **Pose 2** – The second pose.
   + **Weight** – Blend weight.

One way to hand in a float value between `0.0` and `1.0` is a **Float Constant** node. At `0.0` you get 100% of **Pose 1** and 0% of **Pose 2**. At `0.6` the mix is 40% **Pose 1** and 60% **Pose 2**. Other nodes can supply **Weight** too, the **Parameter** node and the **Smoothing** node among them.
   + **Output Pose** – What the two poses blend down to.

### Blend Two Node Attributes

For attribute settings that are shared among the blend node types, see [Blend Node Attributes](animation-editor-blending-poses.md#animation-editor-blending-attributes).

The **Extraction Mode** for the **Blend Two** node is calculated as follows.
+ `S` = Source transform delta
+ `T` = Target transform delta

Root included in mask (or no mask provided):
+ **Blend** = `S` + (`T` - `S`) * weight
+ **Source** = `S`
+ **Target** = `T`

Additive, root excluded from mask:
+ **Blend** = `S`
+ **Source** = `S`
+ **Target** = `Zero`

## Blend Two Additive Node

### Blend Two Additive Node

Taking a pose 1 input as the base, **Blend Two Additive** stacks a pose 2 input on top of it additively.

![[Blend Two Additive node.]](images/actor-animation/char-animation-editor-blendposes-blendtwoadditive.png)

**Note**
This node behaves much like the **Blend Two (Legacy)** node with **Additive** turned on. They part ways in one spot: the **Blend Two (Legacy)** node removes the bind pose as it does an additive blend. Beyond that, pose 2 is assumed by **Blend Two Additive** to already be additive. So for **Blend Two Additive** to mimic the **Blend Two (Legacy)** node, pose 2 would need the bind pose taken out of it first.

**To use the **Blend Two Additive** node**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Create a [blend tree](animation-editor-creating-blend-trees.md).

1. Open the blend tree node you just made by double-clicking it.

1. Open the **Anim Graph Palette** tab, then pick the **Blending** tab.

1. Drag the **Blend Two Additive** node onto the animation graph.
![[On the Anim Graph Palette tab, select the Blending tab, and then drag Blend Two Additive into the animation graph.]](images/actor-animation/char-animation-editor-blendposes-animgraphpalette.png)

1.
![[Blend Two Additive node on the animation graph with inputs and outputs exposed.]](images/actor-animation/char-animation-editor-blendposes-inoutputs.png)

Connect nodes to the following inputs and output:
   + **Pose 1** – The base pose.
   + **Pose 2** – The pose to be added to **Pose 1**.
   + **Weight** – Weight of additive.

One way to hand in a float value between `0.0` and `1.0` is a **Float Constant** node. At `0.0`, **Pose 2** leaves **Pose 1** wholly untouched. At `1.0`, **Pose 2** is layered fully on top of **Pose 1**. Other nodes can supply **Weight** too, the **Parameter** node and the **Smoothing** node among them.
   + **Output Pose** – The blended result, which you can picture as `Pose 1 + (Pose 2 * Weight)`.

### Blend Two Additive Node Attributes

For attribute settings that are shared among the blend node types, see [Blend Node Attributes](animation-editor-blending-poses.md#animation-editor-blending-attributes).

The **Extraction Mode** for the **Blend Two Additive** node brings masking and additive blending into play, which makes it more involved than the **Extraction Mode** used for transitions.

Here's how the **Blend Two Additive** node's motion-extraction output gets calculated.
+ `S` = Source transform delta
+ `T` = Target transform delta

Additive, root included in mask (or no mask provided):
+ **Blend** = `S` + `T` * weight
+ **Source** = `S`
+ **Target** = `T`

Additive, root excluded from mask:
+ **Blend** = `S`
+ **Source** = `S`
+ **Target** = `S`

## Blend Two \(Legacy\) Node

### Blend Two (Legacy) Node

**Blend Two (Legacy)** is around for backward compatibility. For any new content you're authoring, reach for the **[Blend Two](animation-editor-blending-blendtwo.md)** or **[Blend Two Additive](animation-editor-blending-blendtwoadditive.md)** node instead.

## Blending Poses with Blend Nodes

### Blending Poses with Blend Nodes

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

## Pose Subtract Node

### Pose Subtract Node

What the **Pose Subtract** node does is take **Pose 2** out of **Pose 1**. A **Pose Subtract** node hands back the delta between the two (**Pose 1** – **Pose 2**).

**Note**
The **Pose Subtract** node is one way to produce an additive pose. You can then hand that pose to the **Blend Two Additive** node at runtime without authoring it by hand in a DCC. You can't, however, feed the **Pose Subtract** node's output into the **Blend Two (Legacy)** node, because **Blend Two (Legacy)** is built to take a bind pose rather than a pose that's already a delta or additive pose.

**To use the **Pose Subtract** node**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Build a [blend tree](animation-editor-creating-blend-trees.md).

1. Open the blend tree node you just made by double-clicking it.

1. Choose the **Anim Graph Palette** tab, then switch to the **Blending** tab.

1. Drag a **Pose Subtract** node onto the animation graph.

1.

Wire nodes up to these inputs and the output:
   + **Pose 1** – The base pose.
   + **Pose 2** – The pose that gets subtracted from the base pose.
   + **Output Pose** – What the subtraction yields (**Pose 1** - **Pose 2**).

### Pose Subtract Node Attributes

For the attribute settings the blend node types hold in common, refer to [Blend Node Attributes](animation-editor-blending-poses.md#animation-editor-blending-attributes).
