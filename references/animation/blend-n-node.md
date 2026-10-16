# Blend N Node: Blend N Node

<a id="source-blend-n-node"></a> <a id="source-blend-n-node-1"></a>

Up to ten inputs feed the **Blend N** node, and its **Weight** parameter settles which of those inputs come into play and how heavily. Any type of parameter is fair game for the **Weight** input of a **Blend N** node.

`Illustration: The Blend N node properties. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-blending-blend-n.md)).(images/actor-animation/animation-editor-blending-blendn.png)`

**To use the **Blend N** node**

1. From Lumberyard Editor's **Tools** menu, open the **Animation Editor**.

1. Create a [blend tree](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-creating-blend-trees.md).

1. Open the blend tree node you just made by double-clicking it.

1. Open the **Anim Graph Palette** tab, then pick the **Blending** tab.

1. Drag the **Blend N** node onto the animation graph.
`Illustration: On the Anim Graph Palette tab, select the Blending tab, and then drag Blend N into the animation graph. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-blending-blend-n.md)).(images/actor-animation/animation-editor-blending-blendn-select.png)`

1. Connect nodes to the following inputs and output:
   + **Pose 0 to 9** – Pose inputs. Connect one or more inputs.
   + **Weight** – Input that determines which pose inputs to use and their weights.
   + **Output Pose** – Result of the blended poses.
`Illustration: Blend N node on the animation graph with inputs and outputs exposed. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-blending-blend-n.md)).(images/actor-animation/animation-editor-blending-blendn-inoutputs.png)`

1. Select the **Blend N** node.

1. For each pose, enter the **Max weight trigger** in ascending order.
**Example**

With three poses, your values have to climb. Give the lowest value to the first pose and the highest to the last.
`Illustration: Example of ascending order for Max weight trigger values. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-blending-blend-n.md)).(images/actor-animation/animation-editor-blending-blendn-example.png)`

Enter a series of values in an invalid order and the value box turns red and shows a warning.

`Illustration: Example of ascending order for Max weight trigger values. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/animation-editor-blending-blend-n.md)).(images/actor-animation/animation-editor-blending-blendn-error.png)`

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
