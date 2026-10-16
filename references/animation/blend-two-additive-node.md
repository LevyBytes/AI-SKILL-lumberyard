# Blend Two Additive Node: Blend Two Additive Node, Blend Two Additive Node Attributes

<a id="source-blend-two-additive-node"></a> <a id="source-blend-two-additive-node-1"></a> <a id="source-blend-two-additive-node-attributes"></a>

Taking a pose 1 input as the base, **Blend Two Additive** stacks a pose 2 input on top of it additively.

Illustration: Blend Two Additive node. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-blending-blendtwoadditive.md)).(blend-two-additive-node.md)

**Note**
This node behaves much like the **Blend Two (Legacy)** node with **Additive** turned on. They part ways in one spot: the **Blend Two (Legacy)** node removes the bind pose as it does an additive blend. Beyond that, pose 2 is assumed by **Blend Two Additive** to already be additive. So for **Blend Two Additive** to mimic the **Blend Two (Legacy)** node, pose 2 would need the bind pose taken out of it first.

**To use the **Blend Two Additive** node**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Create a [blend tree](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-creating-blend-trees.md).

1. Open the blend tree node you just made by double-clicking it.

1. Open the **Anim Graph Palette** tab, then pick the **Blending** tab.

1. Drag the **Blend Two Additive** node onto the animation graph.
`Illustration: On the Anim Graph Palette tab, select the Blending tab, and then drag Blend Two Additive into the animation graph. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-blending-blendtwoadditive.md)).(images/actor-animation/char-animation-editor-blendposes-animgraphpalette.png)`

1.
`Illustration: Blend Two Additive node on the animation graph with inputs and outputs exposed. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-blending-blendtwoadditive.md)).(images/actor-animation/char-animation-editor-blendposes-inoutputs.png)`

Connect nodes to the following inputs and output:
   + **Pose 1** – The base pose.
   + **Pose 2** – The pose to be added to **Pose 1**.
   + **Weight** – Weight of additive.

One way to hand in a float value between `0.0` and `1.0` is a **Float Constant** node. At `0.0`, **Pose 2** leaves **Pose 1** wholly untouched. At `1.0`, **Pose 2** is layered fully on top of **Pose 1**. Other nodes can supply **Weight** too, the **Parameter** node and the **Smoothing** node among them.
   + **Output Pose** – The blended result, which you can picture as `Pose 1 + (Pose 2 * Weight)`.

### Blend Two Additive Node Attributes

For attribute settings that are shared among the blend node types, see [Blend Node Attributes](blending-poses-with-blend-nodes.md).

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
