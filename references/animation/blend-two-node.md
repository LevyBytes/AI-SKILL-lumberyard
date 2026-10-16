# Blend Two Node: Blend Two Node, Blend Two Node Attributes

<a id="source-blend-two-node"></a> <a id="source-blend-two-node-1"></a> <a id="source-blend-two-node-attributes"></a>

**Blend Two** mixes two input poses according to a weight value. As one example, the **Blend Two** node can ease smoothly from a walk into a run as the character's speed shifts.

Aside from leaving out **Additive Blend** mode, the **Blend Two** node closely resembles the **Blend Two Additive** node.

**To use the **Blend Two** node**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Create a [blend tree](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-creating-blend-trees.md).

1. Open the blend tree node you just made by double-clicking it.

1. Open the **Anim Graph Palette** tab, then pick the **Blending** tab.

1. Drag the **Blend Two** node onto the animation graph.
`Illustration: On the Anim Graph Palette tab, select the Blending tab, and then drag Blend Two into the animation graph. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-blending-blendtwo.md)).(images/actor-animation/char-animation-editor-blendposes-animgraphpalette-blendtwo.png)`

1.
`Illustration: Blend Two node on the animation graph with inputs and outputs exposed. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-blending-blendtwo.md)).(images/actor-animation/char-animation-editor-blendposes-inoutputs-blendtwo.png)`

Connect nodes to the following inputs and output:
   + **Pose 1** – The first pose.
   + **Pose 2** – The second pose.
   + **Weight** – Blend weight.

One way to hand in a float value between `0.0` and `1.0` is a **Float Constant** node. At `0.0` you get 100% of **Pose 1** and 0% of **Pose 2**. At `0.6` the mix is 40% **Pose 1** and 60% **Pose 2**. Other nodes can supply **Weight** too, the **Parameter** node and the **Smoothing** node among them.
   + **Output Pose** – What the two poses blend down to.

### Blend Two Node Attributes

For attribute settings that are shared among the blend node types, see [Blend Node Attributes](blending-poses-with-blend-nodes.md).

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
