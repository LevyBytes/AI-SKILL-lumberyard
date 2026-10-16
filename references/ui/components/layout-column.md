# LayoutColumn: LayoutColumn

<a id="source-layoutcolumn"></a> <a id="source-layoutcolumn-1"></a>

Add a **LayoutColumn** component to arrange child elements into a column. To set it up, put the **LayoutColumn** component on an element and then add children. Whichever order you set in the component properties decides whether the UI system stacks the children top-down or bottom-up inside the column. Any of these can go in a child: a texture or image, a button, a check box, text, plus further columns, rows, grids, and the like.

In the SamplesProject project, the UiFeatures level holds an in-game example of a finished canvas built with the **Layout Column** component. Hit **Ctrl+G** to enter play, then go to **Components**, **Layout Components**, **Layout Column**. There you can look at various child sizes within a column. Hit **Esc** to leave the game.

To open this same canvas in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Layout` directory and open the `SimpleColumn.uicanvas` file.

A ready-made **Layout Column** element can be pulled from the slice library. Doing so drops a simple layout column, already nested, into your **Hierarchy** pane.

**To add a Layout Column element from the slice library**
+ Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), pick **New**, **Element from Slice Library**, **LayoutColumn**.

By default, every child of the layout column gets the same space whatever its content. To reshape an individual child's size, attach the [layout cell](layout-cell.md) component to one child, several, or all of them.

The layout column can also hand out space per child according to content. Switching that on means clearing the **Ignore Default Cell** option found in the **LayoutColumn** component's properties.

The first image shows **Ignore Default Cells** turned on, so the column allots every child identical space whatever it holds.

![Image not found]

The second image shows **Ignore Default Cells** turned off, so the column derives each child's space from what it holds.

![Image not found]

For an example of a finished canvas with the layout column component, open `SimpleColumn.uicanvas` in the LyShineExamples Gem (`\dev\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\`).

**To edit a layout column component**
In the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), open **LayoutColumn** and set the following as needed:
****Padding****
Enter values in pixels, measured from the element's borders.
****Spacing****
Enter values in pixels to set the gap between elements.
****Order****
Pick **Top-to-Bottom** or **Bottom-to-Top** to set the order the children stack in the column.
****Child Alignment****
When the layout's children don't take up all the layout space, this setting decides how they line up.
For **Horizontal**, pick **Left**, **Center**, or **Right** to set the horizontal alignment of the children.
For **Vertical**, pick **Top**, **Center**, or **Bottom** to set the vertical alignment of the children.
****Ignore Default Cell****
On by default, this property has the layout column give every child equal space regardless of content (unless the child carries a [**LayoutCell**](layout-cell.md) component). The column disregards the layout cell's content-based default math.
Clear this option and the column instead uses the children's computed layout cell values to decide how much space each child gets from its contents. For more, see [LayoutCell](layout-cell.md).
