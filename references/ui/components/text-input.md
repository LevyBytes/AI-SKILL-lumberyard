# TextInput: TextInput

<a id="source-textinput"></a> <a id="source-textinput-1"></a>

A **TextInput** component turns an element into something that accepts player input. You'd usually apply it to an element that has an image component plus two text-component child elements—one for placeholder text and one for the entered text.

For in-game examples of finished canvases that use the **TextInput** component, open the level UiFeatures in the SamplesProject project. Press **Ctrl+G** to start the game, then choose **Components**, **Interactable Components**, **TextInput**. The examples show various kinds of text-input behavior across single and multiple lines. Press **Esc** to exit the game.

To open these same canvases in the **UI Editor**, browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\TextInput` directory. The canvases you can open are:
+ `Multiline.uicanvas` – Editing text strings that span multiple lines
+ `SingleLine.uicanvas` – Editing a text string on one line

A prebuilt **TextInput** element is available from the slice library. Adding one creates a text input box, a pause-on state, and the placeholder text "Type here..." in your **Hierarchy** pane automatically.

**To add a TextInput element from the slice library**
+ Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), choose **New**, **Element from Slice Library**, **TextInput**.

**To edit a text input component**
Within the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), expand **TextInput** and adjust the following as needed:
**Interactable**
Refer to [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-interactive-properties.md) for editing the settings shared by interactive components.
**Elements**, **Text**
Choose the element from the list that supplies the text component for the entered text. The list shows child elements carrying text components.
**Elements**, **Placeholder text element**
Choose the element from the list that supplies the text component for the placeholder text. The list shows child elements carrying text components.
**Text editing**, **Selection color**
Click the swatch to pick a different color for the highlighted text.
**Text editing**, **Cursor color**
Click the swatch to pick a different color for the cursor.
**Text editing**, **Max char count**
Type the largest number of characters the text input box allows. Enter `-1` for no limit.
**Text editing**, **Cursor blink time**
Type a value in seconds. Use `0` for no blink, `1` to blink once a second, `2` to blink once every two seconds, and so on.
**Text editing**, **Is password field**
Tick the box and name the replacement character.
**Text editing**, **Clip input text**
Switches the text element's **Overflow mode** to **Clip text** at runtime.
**Actions**, **Change**
Type a text string. It's dispatched as an action on the UI canvas any time the text input changes, such as when a character is typed or deleted.
**Actions**, **End edit**
Type a text string. It's dispatched as an action on the UI canvas whenever the player clicks away from the text input or presses **Enter**.
**Actions**, **Enter**
Type a text string. It's dispatched as an action on the UI canvas when the player presses **Enter**.
