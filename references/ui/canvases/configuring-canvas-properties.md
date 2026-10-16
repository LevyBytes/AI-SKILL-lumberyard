# Configuring Canvas Properties

<a id="source-configuring-canvas-properties-mask-other-components-flipbook-animation-"></a> <a id="source-overview"></a> <a id="source-configuring-canvas-properties"></a> <a id="source-configuring-canvas-properties-1"></a> <a id="source-rendering-properties"></a> <a id="source-input-properties"></a> <a id="source-tooltips-properties"></a> <a id="source-editor-settings-properties"></a>

With no elements selected, the canvas properties show up in the **UI Editor** **Properties** pane.

![Image not found]

### Rendering Properties

How a canvas renders is governed by these properties:
+ **Draw order** – Sets where this canvas draws in relation to the others. Higher values render above lower ones, and canvases sharing a draw order are drawn by Lumberyard in their load order.
+ **Is pixel aligned** – On by default. Sharpens textures by snapping each element corner's position to the closest whole pixel. So a corner of an element rectangle sitting at 123.45, 678.90 becomes 123.00, 679.00.
+ **Is text pixel aligned** – On by default. Crisps up text by rounding text positions down to the nearest pixel, except where fonts are scaled down, in which case the position rounds to the nearest pixel instead. Leave it unchecked and the text position isn't rounded at all. Turning it off can help when, for instance, a text element is going to animate or move.
+ **Render to texture** – Off by default. Turning it on draws the canvas onto a texture rather than to the screen, and you're asked to supply a **Render target name** for it. Any name works, though by convention you prefix it with a **$** symbol so it's clearly not a texture asset.

### Input Properties

How a canvas deals with input is governed by these properties:
+ **Handle positional** – On by default. Makes the canvas respond automatically to positional input — mouse movement, mouse clicks, touch screen input — and to keyboard input as well whenever an interactive UI element is active (one carrying a **Text Input** component, for example).

You'd typically clear this when the canvas needs no input at all, or when your game routes every input itself and only forwards selected ones to the UI system.
+ **Consume all input** – Off by default. With it on, the canvas swallows *all* input events the whole time it's enabled, whether or not it actually handles a given one. Say canvas A sits over canvas B; you probably don't want canvas B reacting to input while A covers it, so you'd turn this on for canvas A. Modal dialog boxes are another good candidate for this setting.
Keep in mind that whenever a canvas set to consume all input loads, it takes the input away from every other loaded canvas — including ones that themselves consume all input.
+ **Handle multi-touch** – Off by default. Switching it on lets the canvas's elements process multi-touch input, which helps when working with touch-based screens such as mobile devices.
+ **Handle navigation** – Off by default. Switching it on makes the canvas respond automatically to navigation input. On a PC, for instance, the arrow keys shift focus between interactive UI elements and **Enter** activates one. We suggest clearing it for canvases that live in the game world.
+ **Navigation threshold** – How far an analog input — a thumbstick, for instance — must travel before a navigation command fires. Accepts decimals from 0 to 1 and defaults to 0.4. Tune it to match how sensitive your UI's input needs to be.
+ **Navigation repeat delay** – How long, in milliseconds, a held navigation command waits before it starts repeating. Defaults to 300 ms. Tune it to suit your UI.
+ **Navigation repeat period** – How long, in milliseconds, passes after the first repeat delay before a held navigation command fires again. Defaults to 150 ms. Tune it to suit your UI.

For example, with a menu list where holding a button steps to the next item, the navigation settings work like this:

1. Hold the button beyond the *navigation threshold* to step to the next item.

1. Keep holding for a span equal to the *navigation repeat delay* to step a second time.

1. Keep holding for a span equal to the *navigation repeat period* to step a third time. From there, every time another navigation-period span elapses while you hold, it steps again.
+ **First focus element** – Shown when **Handle navigation** is on. **First focus element** sets which element takes focus the moment a canvas loads with no mouse present. For more about element navigation, see [First Focus Element](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-firstfocus.md).

### Tooltips Properties

How a canvas shows tooltips is governed by this property:
+ **Tooltip display element** – Picks which element the game shows when a user pauses over an interactive element. Choose one from the drop-down list, which holds the elements on your current canvas that carry the **TooltipDisplay** component. For more about the **Tooltips** components, see [Tooltip Components](../components/tooltip-components.md).

### Editor Settings Properties

UI Editor behavior is governed by these properties:
+ **Snap distance** – How far apart grid positions sit when **Snap to grid** is turned on in the toolbar.
+ **Snap rotation** – How many degrees each rotation step covers when you spin an element in the viewport with the rotation gizmo and **Snap to grid** is on in the toolbar.
+ **Guide color** – The color used for this canvas's guide lines. For more on using guides in **UI Editor**, see [Rulers and Guides](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-rulers-guides.md).
+ **Texture atlases** – The texture atlas this canvas loads. A texture atlas can cut the number of draw calls in some cases, giving your UI better performance. For more on *texture atlases*, see [Using Texture Atlases](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-texture-atlases.md).
