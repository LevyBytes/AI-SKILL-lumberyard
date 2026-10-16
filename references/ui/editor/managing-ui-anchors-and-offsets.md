# Managing UI Anchors and Offsets: Managing UI Anchors and Offsets

<a id="source-managing-ui-anchors-and-offsets"></a> <a id="source-managing-ui-anchors-and-offsets-1"></a>

The anchor and offset settings on the **Transform2D** component let you size and position a UI element relative to the edges of its parent. Every element is required to carry the **Transform2D** component.

Defined by the parent's edges, anchor values always run from `0.00%` to `100.00%`. Offsets, measured in pixels, are taken relative to the anchors.

Anchors and offsets come in handy across a number of cases:
+ Keeping a fixed amount of padding between an element and its parent's edges even as the parent's size changes
+ Pinning an element to one of its parent's corners regardless of how the parent's size or position shifts
+ Building resolution-independent UI elements

As one example, you can keep an element covering the full screen no matter what resolution the screen uses.

**To configure an element's anchors**

1. Within the **Hierarchy** pane of the [**UI Editor**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-using.md), pick the element whose anchors you intend to change.

1. Over in the **Properties** pane, beneath **Transform2D**, pick one of the frequently used anchor placement presets.

1. Pin to the parent's center, a corner, or a point partway along an edge, leaving size untouched.

1. Pin to the left edge, the middle, or the right edge, with vertical size tracking the parent.

1. Pin to the top edge, the middle, or the bottom edge, with horizontal size tracking the parent.

1. Anchor every edge of the element to the parent so that both horizontal and vertical size track the parent. With this preset an element stays full screen even when the resolution changes, provided the canvas is its parent.
![Image not found]

**To further edit (fine tune) an element's anchors**
Within the **Properties** pane, beneath **Transform2D**, set the following under **Anchors** as needed:
+ For **Left**, enter a value between `0.00%` and `100.00%`.
+ For **Right**, enter a value between `0.00%` and `100.00%`.
+ For **Top**, enter a value between `0.00%` and `100.00%`.
+ For **Bottom**, enter a value between `0.00%` and `100.00%`.

Think of each anchor's position as a point on a grid, expressed as a percentage of the parent's edge lengths from left to right and top to bottom. To hold the element's size fixed (so it doesn't grow or shrink with the parent) while still anchoring it to a given horizontal or vertical point relative to the parent, give the top and bottom (or the left and right) anchors matching numbers. Anchors set this way are described as together.

If instead you want, say, the element's left and right edges to each hold a set percentage of the parent and to resize as the parent resizes, give those anchors different numbers. Anchors set this way are described as split.

![Image not found]

**To edit an element's position and size**
Within the **Properties** pane, beneath **Transform2D**, adjust the **Offsets** as needed:
With the element's anchors together, do the following:
+ For **X Pos**, type a pixel value, positive or negative; it nudges the horizontal offset against the left-right anchor.
+ For **Y Pos**, supply a positive or negative pixel value, which nudges the vertical offset against the top-bottom anchor.
While anchors stay together, the parent's size drives only the element's position, never its size. So you're free to size the element yourself, and it stays fixed for as long as the anchors remain together.
+ For **Width**, enter a value in pixels.
+ For **Height**, enter a value in pixels.
With the element's anchors split, do the following:
+ For **Left**, type a pixel value, positive or negative; it nudges the size offset against the element's left anchor.
+ For **Right**, supply a positive or negative pixel value that nudges the size offset against the element's right anchor.
+ For **Top**, give a pixel value, positive or negative; it nudges the size offset against the element's top anchor.
+ For **Bottom**, type a positive or negative pixel value, nudging the size offset against the element's bottom anchor.

**To edit an element's pivot, rotation, and scale**
Within the **Properties** pane, beneath **Transform2D**, set the following under **Pivot**, **Rotation**, and **Scale** as needed:
+ For **Pivot**, choose a pivot preset or type X and Y values where `0` and `1` stand for the element's edges.
+ For **Rotation**, enter a value in degrees.
+ For **X Scale**, enter a value that multiplies the element's width.
+ For **Y Scale**, enter a value that multiplies the element's height.
+ Pick **Scale to Device** when you want the UI element and its children to scale along with the device resolution.

**Note**
An element rotates around, scales from, and has its position measured from its pivot point. That pivot point isn't confined to the element's borders, so you can drop it outside the element entirely.

**Example: Using Anchors to Resize an Element Relative to its Parent**
The example below relies on anchors to scale the element against its parent. The layout column of buttons resizes as needed so it stays on screen. Since that layout column of buttons leaves **Scale to Device** off, the button text keeps its size while the parent button grows or shrinks.

**Note**
The text element can be [configured](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-text.md) on its own.

These are the settings on the layout column of buttons.

**Layout Column element settings**

| Property | Values |
| --- | --- |
| Anchors | Left = 20%, Top = 6%, Right = 80%, Bottom = 94% |
| Pivot | Default settings: X = 0.5, Y = 0.5 |
| Scale to device | None (not selected) |

![Using anchors to resize buttons to stay on the screen.]
