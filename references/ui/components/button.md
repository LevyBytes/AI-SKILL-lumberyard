# Button: Button

<a id="source-button"></a> <a id="source-button-1"></a>

Add a **Button** component to an element to give it button behavior.

![Image not found]

For an in-game example of a finished canvas using the **Button** component, open the level UiFeatures in the SamplesProject project. Hit **Ctrl+G** to enter play, then go to **Components**, **Interactable Components**, **Button**. There you can see the various button styles you're able to build. Hit **Esc** to leave the game.

To open this same canvas in the **UI Editor**, open `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Button\Styles.uicanvas`.

Keep these points in mind:
+ This component is usually placed on an element that has an image component; without a visual or image component present, many of the button's properties do nothing.

+ To put a text label on a button, add a child element carrying a text component.

+ To set borders on a sliced image type, open the **Sprite Editor** by clicking the arrow (open-in) ![Image not found] beside **Sprite path**.

A ready-made **Button** element can be pulled from the slice library. Doing so drops a basic button reading "Button" straight into your **Hierarchy** pane.

**To add a Button element from the slice library**
+ Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), pick **New**, **Element from Slice Library**, **Button**.

**To edit a button component**
In the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md) **Properties** pane, open **Button** and set the following as needed:
****Interactable****
Refer to [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-interactive-properties.md) for editing the shared interactive component settings.
****Actions**, **Click****
Type a string; the UI canvas dispatches it as an action the moment the button is clicked.
