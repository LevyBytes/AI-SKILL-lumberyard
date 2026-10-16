# LayoutCell: Layoutcell, Layoutcolumn, Layoutfitter, Layoutgrid ..., Overview, LayoutCell, Using the LayoutCell Component

<a id="source-layoutcell-layoutcolumn-layoutfitter-layoutgrid-"></a> <a id="source-overview"></a> <a id="source-layoutcell"></a> <a id="source-layoutcell-1"></a> <a id="source-using-the-layoutcell-component"></a>

When you're dealing with cell contents, it helps to keep the layout cell and the **LayoutCell** component apart. A layout cell is the bundle of values that decide the space or area handed to a child of a layout row or column. The **LayoutCell** component, by contrast, changes how a layout cell gets sized. A child of a layout row or column has a layout cell whether or not a **LayoutCell** component is present; the component merely gives you a way to tweak and override the layout cell's default math.

Three values make up a layout cell's properties: a minimum size, a target size, plus an extra size ratio. None of them can be edited straight from the UI Editor; instead they're arrived at in several ways:
+ Components – These components can influence the layout cell size:
  + Image or text – An image's default size turns into the layout cell's target size. With a text component, the string's length and size set that target size instead.
  + Layout row or layout column (added or nested as children) – A layout row or column placed as a child supplies default values that fix the layout cell's minimum and target size. That default works out to its children's combined size, with padding and spacing added in.
**Note**
The **LayoutColumn** and **LayoutRow** components carry a property called **Ignore Default Cells**. Turning it on skips the calculations above and simply gives every child equal space whatever its content. Clear it to have layout cell values worked out from components. For more, see [LayoutColumn](layout-column.md).
+ Fixed default layout cell values – A child with no components that compute their own layout cell values is handed a minimum and target size of 0 along with an extra size ratio of 1. The practical result is even spacing across the children that have no component bearing on the cell's size. Every such cell expands at the same pace to soak up the room available (which is why the extra size ratio is 1).
+ **LayoutCell** component – Attach the **LayoutCell** component when you want to dial in the extra size ratio plus the minimum and target sizes by hand. Anything you enter here trumps the values produced by every other method.

Once layout cell values are worked out, the cell space is handed out like this:

1. First, every child gets its minimum size (**Min Height** or **Min Width**).

1. If room remains, every child gets its target size (**Target Height** or **Target Width**).

1. If room still remains after that, the **Extra Size Ratio** value decides how the leftover space is split. Measured against a child's siblings, the ratio means that a child set to 2 pulls in double the leftover space of a sibling set to 1. Set it to 0 and that child receives nothing more once its target size is met.

### Using the LayoutCell Component

Attach the **LayoutCell** component to a layout row or column's children when you want to supersede the cell's default math.

In the example below, a layout column holds three images as children, each taking up the same amount of space in the column.

![Image not found]

Drop a **LayoutCell** component onto the first image, tick **Min Height**, and set 100, and that child's auto-computed value is superseded — the top image takes on more height than its siblings, which then recalculate to occupy whatever column space is left.

![Image not found]

For the next example, a layout grid sits as a child, and its computed size comes out equal to the two siblings sitting above it.

![Image not found]

But add a **LayoutCell** component to the grid and set a **Min Height** of 100, and the grid as a whole is granted that much space. Adding the **LayoutCell** component to a layout grid's children, on the other hand, does nothing — individual grid spaces are always uniform and stay under the grid parent's control.

![Image not found]

**To edit a LayoutCell component**
In the **Properties** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), open **LayoutCell** and set the following as needed:
****Min Width****
Tick to fix the layout cell's minimum width, then type a value into the box that pops up.
****Min Height****
Tick to fix the layout cell's minimum height, then type a value into the field that pops up.
****Target Width****
Tick to fix the layout cell's target width and type a value into the box that pops up. Where room allows, that target width is handed to the layout cell.
****Target Height****
Tick to fix the target height and type a value into the field that pops up. Where room allows, that target height is handed to the layout cell.
****Extra Width Ratio****
Tick to fix the layout cell's extra width ratio and type a value into the box that pops up. The value works as a ratio weighed against the other elements: should space be left over after the layout cell hits its target size, the **Extra Size Ratio** value distributes what remains.
Because this **Extra Size Ratio** value is gauged against the other children, a child set to 2 draws double the leftover space of a sibling set to 1. Set it to 0 and that child gets nothing further once its target size is reached.
****Extra Height Ratio****
Tick to fix the layout cell's extra height ratio, then type a value into the box that pops up.
