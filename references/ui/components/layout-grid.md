# LayoutGrid: LayoutGrid

<a id="source-layoutgrid"></a> <a id="source-layoutgrid-1"></a>

Add a layout grid component to arrange child elements into a uniform grid. To set it up, put the layout grid component on an element and then add children, which the UI system lays out in a grid pattern. The run direction is yours to set — children can flow left-to-right or the reverse, and likewise upward or downward. Any of these can go in a child: a texture or image, a piece of text, a button, a check box, plus further columns, rows, grids, and the like. Each child's size comes from the **Cell Size** property and ignores the child's own content.

![Image not found]

Inside the SamplesProject project, the UiFeatures level offers an in-game example of a finished canvas built with the **LayoutGrid** component. Hit **Ctrl+G** to enter play, then go to **Components**, **Layout Components**, **Layout Grid**. There you can look at various fill patterns. Hit **Esc** to leave the game.

To open this same canvas in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Layout ` directory and open the `SimpleGrid.uicanvas` file.

A ready-made **Layout Grid** element can be pulled from the slice library. Doing so drops a simple layout grid, already nested, into your **Hierarchy** pane.

**To add a Layout Grid element from the slice library**
+ Within the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), pick **New**, **Element from Slice Library**, **LayoutGrid**.

**To edit a layout grid component**
In the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), open **LayoutGrid** and set the following as needed:
****Padding****
Enter values in pixels, measured from the element's borders.
****Spacing****
Enter values in pixels to set the gap among elements.
****Cell size****
Enter values in pixels to set the size of the child elements.
****Order****
 Set the following as needed:
+  For **Horizontal**, pick **Left-to-Right** or **Right-to-Left** to set the order elements run horizontally.
+ For **Vertical**, pick **Top-to-Bottom** or **Bottom-to-Top** to set the order elements run vertically.
+ For **Starting With**, pick **Horizontal** or **Vertical** to set whether elements run horizontally or vertically first.
****Child Alignment****
When the layout's children don't take up all the layout space, this setting decides how they line up.
For **Horizontal**, pick **Left**, **Center**, or **Right** to set the horizontal alignment of the children.
For **Vertical**, pick **Top**, **Center**, or **Bottom** to set the vertical alignment of the children.
