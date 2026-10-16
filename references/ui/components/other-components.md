# Other Components: Other Components, Fader

<a id="source-other-components"></a> <a id="source-other-components-1"></a> <a id="source-fader"></a>

An element can carry the fader component, the mask component, or both at once.

**Topics**
+ [Fader](other-components.md)
+ [Mask](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-mask.md)
+ [Flipbook Animation](../animation/flipbook-animation.md)

### Fader

A **Fader** component lets you alter the transparency of an element and everything beneath it in one move.

**To try finished, in-game canvases that use a **Fader** component**

1. [Open the Samples Project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md#project-configurator-launch-projects).

1. After Lumberyard Editor starts, choose **File**, **Open** and load the UiFeatures level.

1. Press **Ctrl+G** to play the game.

1. Choose **Components**, **Other Components**, **Fader**. Both a direct fade and an animated fade are available to look at.

1. Press **Esc** to exit the game.

**To open those same canvases within the **UI Editor****
+ Browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Fader` directory.

These are the canvases you can open:
+ `AnimFade.uicanvas`
+ `DirectFade.uicanvas`

**To edit a fader component**

1. From the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), expand **Fader**.

1. For the **Fade** multiplier, drag the slider to a value somewhere between `0` (invisible) and `1` (opaque), then press **Enter**.
