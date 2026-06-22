# Layoutcell, Layoutcolumn, Layoutfitter, Layoutgrid ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: LayoutCell; LayoutColumn; LayoutFitter; LayoutGrid; Nesting Layout Components; LayoutRow; RadioButton; RadioButtonGroup; ScrollBar.

## LayoutCell

### LayoutCell

When you're dealing with cell contents, it helps to keep the layout cell and the **LayoutCell** component apart. A layout cell is the bundle of values that decide the space or area handed to a child of a layout row or column. The **LayoutCell** component, by contrast, changes how a layout cell gets sized. A child of a layout row or column has a layout cell whether or not a **LayoutCell** component is present; the component merely gives you a way to tweak and override the layout cell's default math.

Three values make up a layout cell's properties: a minimum size, a target size, plus an extra size ratio. None of them can be edited straight from the UI Editor; instead they're arrived at in several ways:
+ Components – These components can influence the layout cell size:
  + Image or text – An image's default size turns into the layout cell's target size. With a text component, the string's length and size set that target size instead.
  + Layout row or layout column (added or nested as children) – A layout row or column placed as a child supplies default values that fix the layout cell's minimum and target size. That default works out to its children's combined size, with padding and spacing added in.
**Note**
The **LayoutColumn** and **LayoutRow** components carry a property called **Ignore Default Cells**. Turning it on skips the calculations above and simply gives every child equal space whatever its content. Clear it to have layout cell values worked out from components. For more, see [LayoutColumn](ui-editor-components-layout-column.md).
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
In the **Properties** pane of the [**UI Editor**](ui-editor-using.md), open **LayoutCell** and set the following as needed:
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

## LayoutColumn

### LayoutColumn

Add a **LayoutColumn** component to arrange child elements into a column. To set it up, put the **LayoutColumn** component on an element and then add children. Whichever order you set in the component properties decides whether the UI system stacks the children top-down or bottom-up inside the column. Any of these can go in a child: a texture or image, a button, a check box, text, plus further columns, rows, grids, and the like.

In the SamplesProject project, the UiFeatures level holds an in-game example of a finished canvas built with the **Layout Column** component. Hit **Ctrl+G** to enter play, then go to **Components**, **Layout Components**, **Layout Column**. There you can look at various child sizes within a column. Hit **Esc** to leave the game.

To open this same canvas in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Layout` directory and open the `SimpleColumn.uicanvas` file.

A ready-made **Layout Column** element can be pulled from the slice library. Doing so drops a simple layout column, already nested, into your **Hierarchy** pane.

**To add a Layout Column element from the slice library**
+ Within the [**UI Editor**](ui-editor-using.md), pick **New**, **Element from Slice Library**, **LayoutColumn**.

By default, every child of the layout column gets the same space whatever its content. To reshape an individual child's size, attach the [layout cell](ui-editor-components-layout-cell.md) component to one child, several, or all of them.

The layout column can also hand out space per child according to content. Switching that on means clearing the **Ignore Default Cell** option found in the **LayoutColumn** component's properties.

The first image shows **Ignore Default Cells** turned on, so the column allots every child identical space whatever it holds.

![Image not found]

The second image shows **Ignore Default Cells** turned off, so the column derives each child's space from what it holds.

![Image not found]

For an example of a finished canvas with the layout column component, open `SimpleColumn.uicanvas` in the LyShineExamples Gem (`\dev\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\`).

**To edit a layout column component**
In the **Properties** pane of the [**UI Editor**](ui-editor-using.md), open **LayoutColumn** and set the following as needed:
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
On by default, this property has the layout column give every child equal space regardless of content (unless the child carries a [**LayoutCell**](ui-editor-components-layout-cell.md) component). The column disregards the layout cell's content-based default math.
Clear this option and the column instead uses the children's computed layout cell values to decide how much space each child gets from its contents. For more, see [LayoutCell](ui-editor-components-layout-cell.md).

## LayoutFitter

### LayoutFitter

Add the **LayoutFitter** component to an element to make it resize itself to fit its content. Use it together with components that supply cell sizing data — the **Text** component, the **Image** component (with **ImageType** set to **Fixed**), or the **Layout** components (**Cell**, **Row**, **Column**, **Grid**).

For an in-game example of a finished canvas using the **LayoutFitter** component, open the level UiFeatures in the SamplesProject project. Hit **Ctrl+G** to enter play, then go to **Components**, **Layout Components**, **Layout Fitter**. Hit **Esc** to leave the game.

To open that same canvas in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Layout` directory and open the `\fitter.uicanvas` file.

![Image not found]

**To edit a layout fitter component**
In the **Properties** pane of the [**UI Editor**](ui-editor-using.md), open **LayoutFitter** and set the following as needed:
****Horizontal Fit****
Tick the check box and the element's width shrinks or grows to match its content.
****Vertical Fit****
Tick the check box and the element's height shrinks or grows to match its content.

## LayoutGrid

### LayoutGrid

Add a layout grid component to arrange child elements into a uniform grid. To set it up, put the layout grid component on an element and then add children, which the UI system lays out in a grid pattern. The run direction is yours to set — children can flow left-to-right or the reverse, and likewise upward or downward. Any of these can go in a child: a texture or image, a piece of text, a button, a check box, plus further columns, rows, grids, and the like. Each child's size comes from the **Cell Size** property and ignores the child's own content.

![Image not found]

Inside the SamplesProject project, the UiFeatures level offers an in-game example of a finished canvas built with the **LayoutGrid** component. Hit **Ctrl+G** to enter play, then go to **Components**, **Layout Components**, **Layout Grid**. There you can look at various fill patterns. Hit **Esc** to leave the game.

To open this same canvas in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Layout ` directory and open the `SimpleGrid.uicanvas` file.

A ready-made **Layout Grid** element can be pulled from the slice library. Doing so drops a simple layout grid, already nested, into your **Hierarchy** pane.

**To add a Layout Grid element from the slice library**
+ Within the [**UI Editor**](ui-editor-using.md), pick **New**, **Element from Slice Library**, **LayoutGrid**.

**To edit a layout grid component**
In the **Properties** pane of the [**UI Editor**](ui-editor-using.md), open **LayoutGrid** and set the following as needed:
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

## Nesting Layout Components

### Nesting Layout Components

Layout components can be placed inside other layout components.

Within the SamplesProject project, the UiFeatures level provides an in-game example of a finished canvas with a nested layout. Hit **Ctrl+G** to enter play, then go to **Components**, **Layout Components**, **Nested Layout**. Hit **Esc** to leave the game.

To open that same canvas in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Layout` directory and open the `\NestedLayout.uicanvas`.

The examples below start with one large layout row.

![Image not found]

Inside that layout row sit four columns.

![Image not found]

Column A holds three layout rows. Column B holds two layout grids. Column C holds three images. Column D holds a single large image made of a color.

![Image not found]

In column C, a layout cell component on the top image fixes its minimum height at 120, so it claims more room than the two siblings beneath it, neither of which has a **LayoutCell** component. Column D works the same way: its **LayoutCell** component sets a minimum width of 110, earning it more room than the remaining three columns, none of which carry a **LayoutCell** component.

![Image not found]

## LayoutRow

### LayoutRow

Add a **LayoutRow** component to arrange child elements into a row. To set it up, put the **LayoutRow** component on an element and then add children. Whichever order you set decides whether the UI system runs the children left-to-right or the other way across the row. Any of these can go in a child: a texture or image, a piece of text, a button, a check box, plus further columns, rows, grids, and the like. To govern the size of some or all children, attach the [layout cell](ui-editor-components-layout-cell.md) component to them.

As with **LayoutColumn**, an **Ignore Default Cell** property is available on the **LayoutRow** component. For more, see [LayoutColumn](ui-editor-components-layout-column.md).

![Image not found]

The UiFeatures level in the SamplesProject project carries an in-game example of a finished canvas built with the **Layout Row** component. Hit **Ctrl+G** to enter play, then go to **Components**, **Layout Components**, **Layout Row**. There you can look at various child sizes within a row. Hit **Esc** to leave the game.

To open this same canvas in the **UI Editor**, head to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Layout` directory and open the `SimpleRow.uicanvas` file.

A ready-made **Layout Row** element can be pulled from the slice library. Doing so drops a simple layout row, already nested, into your **Hierarchy** pane.

**To add a Layout Row element from the slice library**
+ Within the [**UI Editor**](ui-editor-using.md), pick **New**, **Element from Slice Library**, **LayoutRow**.

**To edit a layout row component**
In the **Properties** pane of the [**UI Editor**](ui-editor-using.md), open **LayoutRow** and set the following as needed:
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
On by default, this property has the layout row give every child equal space regardless of content (unless the child carries a [**LayoutCell**](ui-editor-components-layout-cell.md) component). The row disregards the layout cell's content-based default math.
Clear this option and the row instead uses the children's computed layout cell values to decide how much space each child gets from its contents. For more, see [LayoutCell](ui-editor-components-layout-cell.md).

## RadioButton

### RadioButton

The **RadioButton** component makes an element act the way a radio button does. You'd normally put it on an element holding two visual children—one shown while the radio button is selected and the other shown while it's cleared.

Pair it with the **RadioButtonGroup** component. That component takes care of selecting and clearing the group's radio buttons and guarantees that no more than one is ever selected.

For in-game examples of finished canvases that use the **RadioButton** component, open the level UiFeatures in the SamplesProject project. Press **Ctrl+G** to start the game, then choose **Components**, **Interactable Components**, **RadioButton**. There you can study assorted behaviors, default settings, and groupings of radio buttons. Press **Esc** to exit the game.

To open these same canvases in the **UI Editor**, browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\RadioButton` directory. The canvases you can open are:
+ `Groups.uicanvas` – Assorted ways to group radio buttons
+ `RadioButton.uicanvas` – Assorted radio button behaviors along with default settings

**To edit a radio button component**
Within the **Properties** pane of the [**UI Editor**](ui-editor-using.md), expand **RadioButton** and adjust the following as needed:
**Interactable**
Refer to [Properties](ui-editor-components-interactive-properties.md) for editing the settings shared by interactive components.
**Elements**, **On**
Choose the element from the list that should appear while the radio button is on (selected).
**Elements**, **Off**
Choose the element from the list that should appear while the radio button is off (cleared).
**Elements**, **Group**
Choose the element from the list that names the group this radio button is part of.
**Value**, **Checked**
Tick the box to flip the radio button's starting state.
**Actions**, **Change**
Type a text string. It's dispatched as an action on the UI canvas whenever the radio button's state changes in any way.
**Actions**, **On**
Type a text string. It's dispatched as an action on the UI canvas when the radio button switches to on (selected).
**Actions**, **Off**
Type a text string. It's dispatched as an action on the UI canvas when the radio button switches to off (cleared).

## RadioButtonGroup

### RadioButtonGroup

The **RadioButtonGroup** component oversees a set of radio buttons. It selects and clears them where appropriate and makes certain that only a single one is selected at any moment. You usually place it on an element whose child radio buttons make up the group.

For in-game examples of finished canvases that use the **RadioButtonGroup** component, open the level UiFeatures in the SamplesProject project. Press **Ctrl+G** to start the game, then choose **Components**, **Interactable Components**, **RadioButton**. There you can study assorted behaviors, default settings, and groupings of radio buttons. Press **Esc** to exit the game.

To open these same canvases in the **UI Editor**, browse to the `\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\RadioButton` directory. The canvases you can open are:
+ `Groups.uicanvas` – Assorted ways to group radio buttons
+ `RadioButton.uicanvas` – Assorted radio button behaviors along with default settings

A ready-made **RadioButtonGroup** element is available from the slice library. Adding one drops a trio of radio buttons into your **Hierarchy** pane automatically.

**To add a RadioButtonGroup element from the slice library**
+ Within the [**UI Editor**](ui-editor-using.md), choose **New**, **Element from Slice Library**, **RadioButtonGroup**.

**To edit a RadioButtonGroup component**
Within the **Properties** pane of the [**UI Editor**](ui-editor-using.md), expand **RadioButtonGroup** and adjust the following as needed:
**Settings**, **Allow uncheck**
Tick this to permit selected radio buttons to be cleared or unchecked.
**Actions**, **Change**
Type a text string. It's dispatched as an action on the UI canvas whenever the radio button group's state changes in any way.

## ScrollBar

### ScrollBar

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
+ Within the [**UI Editor**](ui-editor-using.md), choose **New**, **Element from Slice Library**, **ScrollBarHorizontal** or **ScrollBarVertical**.

**To edit a scroll bar component**
Within the **Properties** pane of the [**UI Editor**](ui-editor-using.md), expand **ScrollBar** and adjust the following as needed:
**Interactable**
Refer to [Properties](ui-editor-components-interactive-properties.md) for editing the settings shared by interactive components.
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
