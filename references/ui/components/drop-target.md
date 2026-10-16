# DropTarget: DropTarget

<a id="source-droptarget"></a> <a id="source-droptarget-1"></a>

Add the **DropTarget** component to build drag-and-drop behavior together with the **Draggable** component.

Since drag-and-drop behavior varies by game, the **Draggable** and **DropTarget** components are built to work alongside scripting or C++ that spells out what the drag and the drop should do.

To attach the **DropTarget** component to a UI element, go through the **Add Component** menu in the **Properties** pane.

The picture below shows a **DropTarget** component example in which color has been wired into the state actions for **Drop States**.

![Image not found]

As with the interactive components, properties like navigation settings and state actions come built into the **DropTarget** component.

**To edit a DropTarget component**
In the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), open **DropTarget** and set the following as needed:
**Drop States**
For a valid or invalid drop state, define how this element and its children appear across color, alpha, sprite, or font. A drop target's drop state is normal by default, meaning nothing is visually overridden.
Mid-drop, a drop target component sits in either the **Valid** or **Invalid** state. Since the component has no built-in sense of what makes a drag-and-drop valid, you rely on a script or C++ to switch it among the **Normal**, **Valid**, and **Invalid** states. That's typically done by connecting to the `UiDropTargetNotifications` bus and watching for the `OnDropHoverStart` and `OnDropHoverEnd` notifications.
**Navigation**
During a drag-and-drop, these navigation settings control keyboard and gamepad navigation. On the keyboard, hitting **Enter** while on a draggable element drops you into drag mode; from there the arrow keys carry it from one drop target to the next, following whatever you configure here.
**Actions, On Drop**
Type a string; the UI canvas emits it as an action each time a draggable comes to rest on this drop target. For finer control, we suggest using the `UiDropTargetNotifications` bus instead.
For a simple drop target Lua script example, open `DropTarget.lua` in `Gems\LyShineExamples\Assets\UI\Scripts\LyShineExamples\DragAndDrop`.
