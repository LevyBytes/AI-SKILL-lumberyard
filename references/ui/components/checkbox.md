# Checkbox: Checkbox

<a id="source-checkbox"></a> <a id="source-checkbox-1"></a>

Add the **Checkbox** component to an element to give it check box behavior. You'd usually put it on an element holding two visual children: one shown while the box is selected and another shown while it's cleared.

![Image not found]

For in-game examples of finished canvases that use the **Checkbox** component, open the level UiFeatures in the SamplesProject project. Hit **Ctrl+G** to enter play, then go to **Components**, **Interactable Components**, **CheckBox**. There you can look at color targets, check box interaction areas, and on/off elements. Hit **Esc** to leave the game.

To open those same canvases in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\CheckBox` directory. The canvases you can open are:
+ `Area.uicanvas` – Examples of different check box interaction areas
+ `ColorTargets.uicanvas` – Examples of different color targets when interacting with the check box
+ `OnOff.uicanvas` – Examples of different check box on and off elements

A ready-made **Checkbox** element can be pulled from the slice library. Doing so drops a basic check box — text reading "Checkbox" plus a check image for the box — straight into your **Hierarchy** pane.

**To add a Checkbox element from the slice library**
+ Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), pick **New**, **Element from Slice Library**, **Checkbox**.

**To edit a check box component**
In the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), open **Checkbox** and set the following as needed:
**Interactable**
Refer to [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-interactive-properties.md) for editing the shared interactive component settings.
**Elements**, **On**
Pick an element from the list to name the entity shown while the check box state is `on` (selected).
**Elements**, **Off**
Pick an element from the list to name the entity shown while the check box state is `off` (cleared).
**Value, Checked**
Tick the box to set the check box's starting state.
**Actions**, **Change**
Type a string; the UI canvas dispatches it as an action whenever the check box's state shifts.
**Actions**, **On**
Type a string that the UI canvas emits as an action once the check box flips to `on` (selected).
**Actions**, **Off**
Type a string that the UI canvas fires as an action once the check box flips to `off` (cleared).
