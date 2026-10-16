# RadioButtonGroup: RadioButtonGroup

<a id="source-radiobuttongroup"></a> <a id="source-radiobuttongroup-1"></a>

The **RadioButtonGroup** component oversees a set of radio buttons. It selects and clears them where appropriate and makes certain that only a single one is selected at any moment. You usually place it on an element whose child radio buttons make up the group.

For in-game examples of finished canvases that use the **RadioButtonGroup** component, open the level UiFeatures in the SamplesProject project. Press **Ctrl+G** to start the game, then choose **Components**, **Interactable Components**, **RadioButton**. There you can study assorted behaviors, default settings, and groupings of radio buttons. Press **Esc** to exit the game.

To open these same canvases in the **UI Editor**, browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\RadioButton` directory. The canvases you can open are:
+ `Groups.uicanvas` – Assorted ways to group radio buttons
+ `RadioButton.uicanvas` – Assorted radio button behaviors along with default settings

A ready-made **RadioButtonGroup** element is available from the slice library. Adding one drops a trio of radio buttons into your **Hierarchy** pane automatically.

**To add a RadioButtonGroup element from the slice library**
+ Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), choose **New**, **Element from Slice Library**, **RadioButtonGroup**.

**To edit a RadioButtonGroup component**
Within the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), expand **RadioButtonGroup** and adjust the following as needed:
**Settings**, **Allow uncheck**
Tick this to permit selected radio buttons to be cleared or unchecked.
**Actions**, **Change**
Type a text string. It's dispatched as an action on the UI canvas whenever the radio button group's state changes in any way.
