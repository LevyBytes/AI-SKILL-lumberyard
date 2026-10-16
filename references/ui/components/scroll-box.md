# ScrollBox: Scrollbox, Uispawner Component, Text, Textinput ..., Overview, ScrollBox

<a id="source-scrollbox-uispawner-component-text-textinput-"></a> <a id="source-overview"></a> <a id="source-scrollbox"></a> <a id="source-scrollbox-1"></a>

A **ScrollBox** component lets you show content—images or text, say—inside a scrollable region.

It's commonly used together with a mask component, which conceals whatever falls outside the masked region.

For in-game examples of finished canvases that use the **ScrollBox** component, open the level UiFeatures in the SamplesProject project. Press **Ctrl+G** to start the game, then choose **Components**, **Interactable Components**, **ScrollBox**. The examples cover assorted scrolling and snapping choices, nested scroll boxes, and how scroll boxes interact with other components. To quit, press **Esc**.

To open these same canvases in the **UI Editor**, browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\ScrollBox` directory. The canvases you can open are:
+ `Interactions.uicanvas` – How scroll boxes play with other interactive components
+ `Nested.uicanvas` – Scroll boxes placed inside one another
+ `Scrolling.uicanvas` – The range of scrolling modes: horizontal, vertical, 2D, and unconstrained
+ `Snapping.uicanvas` – The range of snapping modes

A prebuilt **ScrollBox** element is available from the slice library. Adding one creates mask, content, and image elements nested under it in your **Hierarchy** pane automatically.

**To add a ScrollBox element from the slice library**
+ Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), choose **New**, **Element from Slice Library**, **Scrollbox**.

The element called **ScrollBox** (1) carries the **ScrollBox** component (2). You can assign an image to that **ScrollBox** element's **Image** component (3), which serves as the visual frame around the scroll box. Since the mask element and its children render in front of the scroll box element, only the edges of that image on the **ScrollBox** component remain visible. Grow or shrink the visible portion of this image by tweaking the offsets in the mask element's [**Transform2D**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-anchors.md) component.

The element called **Mask** carries a [**Mask**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-mask.md) component, which forms the viewport you see the content through. For a custom mask, assign an image to that **Mask** element's **Image** component. Content renders within the mask's visible region, while the mask's transparent region hides it.

**To edit a scroll box component**
Within the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), expand **ScrollBox** and adjust the following as needed:
**Interactable**
Refer to [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-interactive-properties.md) for editing the settings shared by interactive components.
**Content**, **Content element**
Choose the element from the list that holds the content shown inside the scroll box.
**Content**, **Initial scroll offset**
Type how far the content element's pivot point starts out from the parent element's pivot point.
**Content**, **Constrain scrolling**
Tick the box to stop content from scrolling past its own edges.
**Content**, **Snap**
Choose a snapping mode:
+ **None** – No snapping.

+ **To children** – On releasing a drag, the content element shifts so the nearest child element's pivot point lands on the parent element's pivot point. This is handy for, say, centering a child element in the scroll box once dragging ends.

+ **To grid** – On releasing a drag, the content element's pivot point lands on a multiple of the grid spacing measured from the parent element's pivot point.

**Horizontal scrolling**, **Enabled**
Tick the box to let content scroll horizontally. Rotating the element or its parent rotates the scrolling axis along with it. Horizontal scrolling can run at the same time as vertical scrolling to allow scrolling both ways.
**Horizontal scrolling**, **Scrollbar element**
Choose the element from the list that holds the horizontal scroll bar tied to the scroll box.
**Horizontal scrolling**, **Scrollbar visibility**
Choose how the horizontal scroll bar's visibility behaves:
+ **Always visible** – The bar never disappears.

+ **Auto hide** – The bar disappears whenever it isn't needed, and its size adapts to whether the vertical scroll bar is showing.

+ **Auto hide and resize view area** – Behaves like **Auto hide**, except the view area also shrinks while the bar shows and grows once the bar is gone.

**Vertical scrolling**, **Enabled**
Tick the box to let content scroll vertically. Rotating the element or its parent rotates the scrolling axis along with it. Vertical scrolling can run at the same time as horizontal scrolling to allow scrolling both ways.
**Vertical scrolling**, **Scrollbar element**
Choose the element from the list that holds the vertical scroll bar tied to the scroll box.
**Vertical scrolling**, **Scrollbar visibility**
Choose how the vertical scroll bar's visibility behaves:
+ **Always visible** – The bar stays on screen at all times.

+ **Auto hide** – The bar tucks away when unneeded, sizing itself around whether the vertical scroll bar is shown.

+ **Auto hide and resize view area** – Like auto hide, but the view area contracts while the bar is shown and expands once it's hidden.

**Actions**, **Change**
Set the action fired during dragging each time the position shifts.
**Actions**, **End change**
Set the action fired once a drag motion finishes.
