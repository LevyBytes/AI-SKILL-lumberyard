# Text: Text, Text Markup, Styling Tags and Attributes

<a id="source-text"></a> <a id="source-text-1"></a> <a id="source-text-markup"></a> <a id="source-styling-tags-and-attributes"></a>

A **Text** component attaches a text string to an element.

**To try finished, in-game canvases that use text components**

1. From Lumberyard Editor, inside the [Samples Project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-project-samples.md), open the UiFeatures level.

1. Press **Ctrl+G** to play the game, then choose, in this order, **Components**, **Visual Components**, and **Text**. The level showcases text alignment, color and alpha, styling markup, overflow and wrapping, and character and line spacing.

1. Press **Esc** to exit the game.

To view the same canvases in the **UI Editor**, browse to the `lumberyard_version\dev\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Text` directory.

The canvases you can open are:
+ `Alignment.uicanvas` – Lining text up within its element rectangle
+ `ColorAlpha.uicanvas` – Applying various colors and transparency levels
+ `StylingMarkup.uicanvas` – Mixing styles, colors, and fonts across one string to restyle text
+ `ImageMarkup.uicanvas` – Tucking images into text
+ `OverflowWrap.uicanvas` – The assorted wrap and overflow choices

Head to the **Properties** pane of the [UI Editor] to set up the **Text** component's options.

**Text Settings**

| Name | Description |
| --- | --- |
| Text | Type the text string you want and press **Enter**. You can layer on [text styling markup](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-text.md#ui-editor-component-text-styling-markup) too. |
| Enable markup | When ticked, the string is scanned for markup tags. See [Text Markup](markup.md) for details. |
| Color | Click the swatch to pick a different color. |
| Alpha | Drag the slider to an alpha somewhere from **0** to **1**. |
| Font path | Click the button and choose a `.font` file. See [Adding New Fonts](../adding-new-fonts.md) for details. |
| Font size | Type a size and press **Enter**. |
| Font effect | Pick an effect from the list. Which effects are offered depends on the `.font` file. |
| Horizontal text alignment | Pick **Left**, **Center**, or **Right** to align text against the element's left and right edges. |
| Vertical text alignment | Pick **Top**, **Center**, or **Bottom** to align text against the element's top and bottom edges. |
| Overflow mode | Pick **Overflow** to let text spill past the element's edges. Pick **Clip text** to hide, or clip, whatever runs beyond those edges. |
| Wrap text | Pick **No wrap** to keep text on one line. Pick **Wrap text** to let it break across separate lines. |

### Text Markup

You can dress up your game UI text with bold and italic styling, more than one color, and more than one font, all inside a single string. Embedding images in the text is possible too.

To pull this off, type particular tags straight into the **Text** box alongside your string. The lightweight markup language borrows loosely from HTML.

Using the text styling markup feature requires a font family `*.fontfamily` asset file in the **Font path** setting, not a lone `.font` asset file. For more about adding font families to a project, see [Implementing New Fonts](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-fonts.md).

**To use text styling markup**

1. In the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), give an element on your canvas a **Text** component (or edit one it already has).

1. With that element selected, set its **Font path** property to a `*.fontfamily` file in the **Properties** pane.

1. Type a string carrying markup styling into the **Text** box. The next section has examples.

### Styling Tags and Attributes

**Example**
These are the tags and attributes available for styling text with markup:
**Bold** tag: **

**Italic** tag: *

**Font color** tag: 

**Font face** tag:
