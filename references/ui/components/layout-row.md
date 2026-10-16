# LayoutRow: LayoutRow

<a id="source-layoutrow"></a> <a id="source-layoutrow-1"></a>

Add a **LayoutRow** component to arrange child elements into a row. To set it up, put the **LayoutRow** component on an element and then add children. Whichever order you set decides whether the UI system runs the children left-to-right or the other way across the row. Any of these can go in a child: a texture or image, a piece of text, a button, a check box, plus further columns, rows, grids, and the like. To govern the size of some or all children, attach the [layout cell](layout-cell.md) component to them.

As with **LayoutColumn**, an **Ignore Default Cell** property is available on the **LayoutRow** component. For more, see [LayoutColumn](layout-column.md).

![Image not found]

The UiFeatures level in the SamplesProject project carries an in-game example of a finished canvas built with the **Layout Row** component. Hit **Ctrl+G** to enter play, then go to **Components**, **Layout Components**, **Layout Row**. There you can look at various child sizes within a row. Hit **Esc** to leave the game.

To open this same canvas in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Layout` directory and open the `SimpleRow.uicanvas` file.

A ready-made **Layout Row** element can be pulled from the slice library. Doing so drops a simple layout row, already nested, into your **Hierarchy** pane.

**To add a Layout Row element from the slice library**
+ Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), pick **New**, **Element from Slice Library**, **LayoutRow**.

**To edit a layout row component**
In the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), open **LayoutRow** and set the following as needed:
****Padding****
Enter values in pixels, measured from the element's borders.
****Spacing****
Enter values in pixels to set the gap between elements.
****Order****
Pick **Left-to-Right** or **Right-to-Left** to set the order the children run in the row.
****Child Alignment****
When the layout's children don't take up all the layout space, this setting decides how they line up.
For **Horizontal**, pick **Left**, **Center**, or **Right** to set the horizontal alignment of the children.
For **Vertical**, pick **Top**, **Center**, or **Bottom** to set the vertical alignment of the children.
****Ignore Default Cell****
On by default, this property has the layout row give every child equal space regardless of content (unless the child carries a [**LayoutCell**](layout-cell.md) component). The row disregards the layout cell's content-based default math.
Clear this option and the row instead uses the children's computed layout cell values to decide how much space each child gets from its contents. For more, see [LayoutCell](layout-cell.md).
