# RadioButton: RadioButton

<a id="source-radiobutton"></a> <a id="source-radiobutton-1"></a>

The **RadioButton** component makes an element act the way a radio button does. You'd normally put it on an element holding two visual children—one shown while the radio button is selected and the other shown while it's cleared.

Pair it with the **RadioButtonGroup** component. That component takes care of selecting and clearing the group's radio buttons and guarantees that no more than one is ever selected.

For in-game examples of finished canvases that use the **RadioButton** component, open the level UiFeatures in the SamplesProject project. Press **Ctrl+G** to start the game, then choose **Components**, **Interactable Components**, **RadioButton**. There you can study assorted behaviors, default settings, and groupings of radio buttons. Press **Esc** to exit the game.

To open these same canvases in the **UI Editor**, browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\RadioButton` directory. The canvases you can open are:
+ `Groups.uicanvas` – Assorted ways to group radio buttons
+ `RadioButton.uicanvas` – Assorted radio button behaviors along with default settings

**To edit a radio button component**
Within the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), expand **RadioButton** and adjust the following as needed:
**Interactable**
Refer to [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-interactive-properties.md) for editing the settings shared by interactive components.
**Elements**, **On**
Choose the element from the list that should appear while the radio button is on (selected).
**Elements**, **Off**
Choose the element from the list that should appear while the radio button is off (cleared).
**Elements**, **Group**
Choose the element from the list that names the group this radio button is part of.
**Value**, **Checked**
Tick the box to flip the radio button's starting state.
**Actions**, **Change**
Type a text string. It's dispatched as an action on the UI canvas whenever the radio button's state changes in any way.
**Actions**, **On**
Type a text string. It's dispatched as an action on the UI canvas when the radio button switches to on (selected).
**Actions**, **Off**
Type a text string. It's dispatched as an action on the UI canvas when the radio button switches to off (cleared).
