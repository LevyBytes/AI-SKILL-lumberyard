# Tooltip Components: Tooltip Components, Tooltip, TooltipDisplay

<a id="source-tooltip-components"></a> <a id="source-tooltip-components-1"></a> <a id="source-tooltip"></a> <a id="source-tooltipdisplay"></a>

An element can take a **Tooltip** component, a **TooltipDisplay** component, or both. They let a tooltip pop up while the pointer hovers over an interactive element.

For in-game examples of finished canvases that use **Tooltip** components, open the level UiFeatures in the SamplesProject project. Press **Ctrl+G** to start the game, then choose **Components**, **Other Components**, **Tooltips**. The examples cover tooltip text choices and display styles. Press **Esc** to exit the game.

To open these same canvases in the **UI Editor**, browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Tooltips` directory.

The canvases you can open are:
+ `TextOptions.uicanvas`
+ `Tooltips.uicanvas`

### Tooltip

A **Tooltip** component holds the tooltip's text. Put a tooltip component on any interactive element that should show a tooltip in the pause state.

**To edit a tooltip component**

1. Within the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), expand **Tooltip**.

1. Type a text string.

### TooltipDisplay

The **TooltipDisplay** component sets out how the tooltip displays. Put a **TooltipDisplay** component on whichever element will visually stand in for the tooltip. You also have to point the canvas's [**Tooltip display element**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-canvas-properties.md#editor-properties-tooltips) property at this element. For more, see [Configuring Canvas Properties](../canvases/configuring-canvas-properties.md).

**To edit a TooltipDisplay component**
+ Within the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), expand **TooltipDisplay** and use the following settings as needed:
**Trigger Mode (v1.24 and later)**
Pick what triggers the tooltip:
  + **On Hover** – The tooltip shows up while the pointer is over the interactive element and vanishes once the pointer leaves it.
  + **On Press** – The tooltip shows up while the interactive element is pressed and held, and vanishes when the press lets go. Keep in mind the pointer may already be somewhere else on the canvas by the time the release happens.
  + **On Click** – The tooltip shows up on a pointer click—a press plus a release—on the interactive element. It vanishes on the next pointer click anywhere on the canvas. Note that clicking the same entity hides the tooltip, which then comes back after the **Delay time** you set.
On mobile devices, **On Press** or **On Click** is often preferable to **On Hover**.
Whatever the trigger, the tooltip's appearance is held back by the **Delay time** value. And in every case the tooltip disappears after a fixed span set by Lumberyard, no matter what the trigger conditions otherwise call for.
**Auto position**
Places the element automatically according to the positioning mode. That mode comes from the **Positioning** property.
**Positioning**
Pick a positioning mode:
  + **Offset from mouse** – Place the element so its pivot sits a set distance from the pointer. That distance comes from the **Offset** property.
  + **Offset from element** – Place the element so its pivot sits a set distance from the pivot of whatever element triggered the tooltip display.
**Offset**
The offset applied when the element is positioned automatically.
**Auto size**
Resizes the element on its own to fit the tooltip string. The text element is a child of the element, and its text comes from the **Text** property. With **Auto size** on, keep the text element's anchors spread apart so the text element can expand and contract with its parent.
**Text**
The child element that displays a tooltip string.
**Delay time**
How long to wait before the element appears.
**Display time**
How long the element stays on screen.
**Show sequence**
The animation sequence played as the element is about to appear.
**Hide sequence**
The animation sequence played as the element is about to disappear.
