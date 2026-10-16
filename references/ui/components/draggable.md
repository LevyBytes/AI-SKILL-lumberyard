# Draggable: Draggable

<a id="source-draggable"></a> <a id="source-draggable-1"></a>

Add the **Draggable** component to a UI element to let it be moved around the screen from one spot to another. Pair the **Draggable** component with the **DropTarget** component so a drag can begin on the draggable element and finish on the drop target element. Drag-and-drop turns up often in UI screens — an inventory system is one example.

Since drag-and-drop behavior varies by game, the **Draggable** and **DropTarget** components are built to work alongside scripting or C++ that spells out what the drag and the drop should do.

![Image not found]

To attach the draggable component to a UI element, go through the **Add Component** menu in the **Properties** pane.

The picture below shows a **Draggable** component example in which color has been wired into the state actions for **Drag States**.

![Image not found]

As an interactive component, the **Draggable** component carries the standard [interactive properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-interactive-properties.md).

**To edit a Draggable component**
In the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), open **Draggable** and set the following as needed:
**Interactable**
Refer to [Properties](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-interactive-properties.md) for editing the shared interactive component settings.
**Drag States**
For any given drag state, define how this element and its children look in terms of color, alpha, sprite, or font.
While it isn't being dragged, an element with a draggable component falls back on the interactable states (pause on, pressed, and disabled).
Once it is being dragged, though, the draggable component picks up three more states:
+ **Normal** – The automatic state the moment a drag begins.

+ **Valid** – Generally used while the draggable component pauses over a valid drop target. A script you write, or C++ that hooks into the `UiDropTargetNotificationBus` and watches for the `OnDropHoverStart` method, decides this state.

+ **Invalid** – Generally used while a draggable component pauses over an invalid drop target. A script you write, or C++, decides this state. When a valid drag state fires, a notification goes out automatically over the `UiDropTargetNotificationBus`.

A script or C++ can drive the **Draggable** component's drag state through the `UiDraggableBus`. It can likewise set the **DropTarget**'s drop state to show the user which drop targets are valid.
For a simple drag Lua script example, open `DraggableElement.lua` in `Gems\LyShineExamples\Assets\UI\Scripts\LyShineExamples\DragAndDrop`.
