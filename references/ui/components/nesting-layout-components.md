# Nesting Layout Components: Nesting Layout Components

<a id="source-nesting-layout-components"></a> <a id="source-nesting-layout-components-1"></a>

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
