# Tweener Sample Level: Tweener Sample Level

<a id="source-tweener-sample-level"></a> <a id="source-tweener-sample-level-1"></a>

For a working example level built around tweeners, turn to the [Samples Project](../../samples/samples-project.md).

**To see example Scripted Entity Tweeners in action**

1. From Lumberyard Editor, inside the [Samples Project](../../samples/samples-project.md), open the level `Samples\ScriptedEntityTweenerSample\SampleFullscreenAnimation`.
Illustration: Example level that uses Scripted Entity Tweener. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-sample.md)).

1. Enter gameplay mode by pressing **Ctrl+G**. Tweeners drive the animation of the header, list items, earth, stars, and spaceship.
Illustration: Animated demonstration of the Sample Level for Tweeners ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-sample.md)).

1. Hit **Esc** to leave.

**To view the sample UI canvas**

1. Open the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md).

1. Choose **File**, **Open Canvas**.

1. Browse to the `lumberyard_version\dev\SamplesProject\UI\Canvases\ScriptedEntityTweenerSample` directory and pick `MenuAnimateInSample.uicanvas`.

**To view the sample Lua Script with the tweener code**

1. From the **Hierarchy** pane, select **MenuSample**.

1. Within the **Properties** pane, under the **Lua Script** component, beside **Script**, choose the **{ }** icon. The `samplescreenanimation` script then opens in the **Lua Editor**.
Illustration: Select the Lua script for the sample tweener code. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-sample.md)).

1. Look at how the script puts the listed parameters to use. For the complete parameter list, see [Tweener Parameters](tweener-parameters.md).

Give these a try:
   + Adjust the `[`easeMethod`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-animating-tweener-parameters.md#ui-animating-tweener-easemethod)` parameter, particularly on the blocks containing `id = self.Properties.CharacterImage`, which stand for the spaceship.
   + Raise or lower the `duration` parameter.
   + Alter the starting position **["x"]** and **["y"]**.

1. Save what you changed and close the **Lua Editor**.

1. Back in the **UI Editor**, choose **Preview** at the top right to watch how your edits play out in the game UI.
