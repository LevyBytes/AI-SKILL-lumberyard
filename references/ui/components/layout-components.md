# Layout Components: Layout Components

<a id="source-layout-components"></a> <a id="source-layout-components-1"></a>

Just like the other UI components, layout components set the layout properties of your game's interface. To arrange your elements, the UI system offers four layout components: **LayoutColumn**, **LayoutRow**, **LayoutGrid**, and **LayoutCell**. Layout components can also be nested.

**Topics**
+ [LayoutColumn](layout-column.md)
+ [LayoutRow](layout-row.md)
+ [LayoutGrid](layout-grid.md)
+ [LayoutCell](layout-cell.md)
+ [LayoutFitter](layout-fitter.md)
+ [Nesting Layout Components](nesting-layout-components.md)

**LayoutColumn**
Put the **LayoutColumn** component on an element to turn it into a layout column. As you add children to that column, it hands each one a layout cell. The column scales those cells based both on how many children you've added and on the values the children's own layout cells supply.

**LayoutRow**
Put the **LayoutRow** component on an element to turn it into a layout row. As with the column, the layout row hands each child a layout cell. It scales those cells based both on how many children you've added and on the values the children's own layout cells supply.

**LayoutGrid**
Put the **LayoutGrid** component on an element to turn it into a layout grid, which arranges children into a grid. Unlike the row and column, though, the grid doesn't rely on layout cells; the **LayoutGrid** component's properties set its children's size.

**LayoutCell**
Put the **LayoutCell** component on the children of a layout row or column to tailor how each cell's size is worked out. A layout cell is a programmatic notion whose properties describe a child element's area. Every time you add a child to a layout row or column, that child picks up layout cell properties (not shown in the **UI Editor**) that set the size of its space. Adding the **LayoutCell** component to the child lets you override those calculated properties. For more, see [LayoutCell](layout-cell.md).

**LayoutFitter**
Put the **LayoutFitter** component on an element to make it resize itself to fit its content. Use it together with components that supply cell sizing data — text, image (with **ImageType** set to **Fixed**), or layout components (cell, row, column, grid). For more, see [LayoutFitter](layout-fitter.md).
