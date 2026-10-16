# Slider: Slider

<a id="source-slider"></a> <a id="source-slider-1"></a>

Apply the **Slider** component to make an element act like a slider. You typically attach it to an element holding three visual children: one direct child named **Track**, plus two children of that track named **Fill** and **Handle**.

For in-game examples of finished canvases using the **Slider** component, load the level UiFeatures in the project SamplesProject. Hit **Ctrl+G** to start play, then pick **Components**, **Interactable Components**, **Slider**. There you can study assorted slider behaviors and layouts. Hit **Esc** to leave the game.

To inspect those same canvases inside the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Slider` directory. The canvases available are:
+ `Behavior.uicanvas` – Demonstrations of slider behaviors like fill type, handles, and buttons that drive the slider
+ `Rotation.uicanvas` – A demonstration of slider positioning

The slice library offers a prebuilt **Slider** element. Pulling it in automatically generates the slider's track, fill, and handle in your **Hierarchy** pane.

**To add a Slider element from the slice library**
+ Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), pick **New**, **Element from Slice Library**, **Slider**.

**To edit a slider component**
Inside the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), expand **Slider** and set the following as needed:
**Interactable**
Consult [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-interactive-properties.md) for editing the shared interactive component settings.
**Elements**, **Track**
Pick an element from the list to supply the slider's background and to bound how far the manipulator travels.
**Elements**, **Fill**
Pick an element from the list to supply the slider's background running from the lower limit up to the center of the manipulator.
**Elements**, **Manipulator**
Pick an element from the list to serve as the slider's movable knob.
**Value**, **Value**
Type the slider's starting value.
**Value**, **Min**
Type the slider's lower limit.
**Value**, **Max**
Type the slider's upper limit.
**Value**, **Stepping**
Type the step amount. For instance, `1` restricts the slider to whole integers.
**Actions**, **Change**
Type a text string. It's emitted as an action on the UI canvas once the slider settles on a new value.
**Actions**, **End Change**
Type a text string. The UI canvas receives it as an action while the slider's value is in flux.
