# ScrollBar: ScrollBar

<a id="source-scrollbar"></a> <a id="source-scrollbar-1"></a>

A **ScrollBar** component supplies a draggable bar, or handle, that you use to adjust settings or scroll through a scroll box.

For in-game examples of finished canvases that use the **ScrollBar** component, open the level UiFeatures in the SamplesProject project. Press **Ctrl+G** to start the game, then choose **Components**, **Interactable Components**, **ScrollBar**. The examples cover assorted scroll bar positioning and handle styles, scroll bars combined with scroll boxes, and visibility choices. Press **Esc** to exit the game.

To open these same canvases in the **UI Editor**, browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\ScrollBar` directory. The canvases you can open are:
+ `ScrollBoxes.uicanvas` – Scroll bars working in tandem with scroll boxes
+ `Simple.uicanvas` – A scroll bar driven by basic logic
+ `Visibility.uicanvas` – How a scroll bar's visibility choices behave next to scroll boxes

Here's a horizontal scroll bar:

And here's an image inside a scroll box carrying both a horizontal and a vertical scroll bar:

Starting in Lumberyard version 1.24, the scroll bar can also fade out by itself while idle:

You're able to drop in a prefabricated horizontal or vertical scroll bar element. Doing so spawns a handle nested under it in your **Hierarchy** pane automatically.

A prebuilt **ScrollBarHorizontal** or **ScrollBarVertical** element is available from the slice library. Adding one builds the scroll bar along with its handle in your **Hierarchy** pane automatically.

**To add a ScrollBar element from the slice library**
+ Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), choose **New**, **Element from Slice Library**, **ScrollBarHorizontal** or **ScrollBarVertical**.

**To edit a scroll bar component**
Within the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), expand **ScrollBar** and adjust the following as needed:
**Interactable**
Refer to [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-interactive-properties.md) for editing the settings shared by interactive components.
**Elements**, **Handle**
Choose the element from the list that supplies the scroll bar's movable handle.
**Values**, **Orientation**
Choose how the scroll bar is oriented:
+ **Horizontal** – The handle travels side to side.

+ **Vertical** – The handle travels top to bottom.

**Values**, **Value**
Type the scroll bar's starting value (**0.0** to **1.0**).
**Values**, **Handle size**
Type the handle's size relative to the scroll bar (**0.0** to **1.0**).
**Values**, **Min handle size**
Type the smallest handle size, measured in pixels.
**Actions**, **Change**
Type a text string. It's dispatched as an action on the UI canvas when the scroll bar's value changes.
**Actions**, **End Change**
Type a text string. It's dispatched as an action on the UI canvas once the scroll bar is done changing values.
**Fade**, **Auto Fade When Not In Use** (v1.24 and later)
Tick the box to let the scrollbar fade to transparency after sitting unused for a set period. Set that period in **Fade Delay**.
**Fade**, **Fade Delay** (v1.24 and later)
Type how many seconds pass before the scrollbar starts fading to transparency. Needs **Auto Fade When Not In Use** ticked.
**Fade**, **Fade Speed** (v1.24 and later)
Type how many seconds the scrollbar takes to fade all the way to transparency. Needs **Auto Fade When Not In Use** ticked.
