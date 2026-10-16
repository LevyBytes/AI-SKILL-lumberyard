# Debugging UI Canvases: Debugging UI Canvases, ui_DisplayCanvasData, ui_DisplayDrawCallData

<a id="source-debugging-ui-canvases"></a> <a id="source-debugging-ui-canvases-1"></a> <a id="source-ui_displaycanvasdata"></a> <a id="source-ui_displaydrawcalldata"></a>

The console commands and console variables below surface debug information about the UI while your game runs.

[ui_DisplayCanvasData](ui-display-canvas-data.md)

[ui_DisplayDrawCallData](ui-display-canvas-data.md)

[ui_DisplayElemBounds](ui-display-elem-bounds.md)

[ui_DisplayTextureData](ui-display-elem-bounds.md)

[ui_ReportDrawCalls](ui-display-elem-bounds.md)

### ui_DisplayCanvasData

Reports canvas data for canvases that are enabled or loaded.

| Value | Description |
| --- | --- |
| 0 | Off. |
| 1 | Prints one line of info per loaded canvas. |
| 2 | Prints info only for enabled canvases. |

The example below reports data for five loaded UI canvases.

Each column is explained in the following table.

| **Column** | **Description** |
| --- | --- |
| NN | Where this canvas sits in the list, which runs in draw order. |
| Name | The canvas's leaf name. |
| En | Whether it's turned on. |
| Po | Whether it accepts positional inputs (mouse input, for example). |
| Na | Whether navigation is switched on for it. |
| DO | The draw order, which sorts the list of loaded canvases. |
| nElem | How many UI elements the canvas holds. |
| nEnab | How many enabled UI elements the canvas holds. An element under a disabled parent isn't counted. |
| nRend | How many enabled renderable elements the canvas holds (the count of images, text, and particle effects being drawn). |
| nRCtrl | How many enabled "render control" elements the canvas holds (masks and faders). |
| nImg | How many enabled UI elements carry UiImageComponents. |
| nText | How many enabled UI elements carry UiTextComponents. |
| nMask | How many enabled UI elements carry UiMaskComponents. |
| nFadr | How many enabled UI elements carry UiFaderComponents. |
| nIntr | How many enabled UI elements carry interactable components (Button, Slider, TextInput, and so on). |
| nUpdt | How many enabled UI elements carry components that listen for updates (that is, ones that might act every frame). |
| ActiveInt | The name of this canvas's active interactable, if there is one. |
| HoverInt | The name of this canvas's current hover interactable, if there is one. |

### ui_DisplayDrawCallData

Reports how many draw calls go into rendering UI canvases. It's handy for performance tuning and debugging.

| Value | Description |
| --- | --- |
| 0 | Hides the display. |
| 1 | Shows the display. |

The example data below shows draw call info for four UI canvases.

Each column is explained in the following table.

| Column | Description |
| --- | --- |
| NN | The canvas's position in the list, ordered the way they're drawn. |
| Name | Its leaf canvas name. |
| nDraw | How many draw calls there are. |
| nPrim | How many primitives there are (images and text strings, for example). |
| nTris | How many triangles the UI renders. |
| nMask | How many mask render nodes sit in the render graph. |
| nRTs | How many render target render nodes sit in the render graph. |
| nUTex | How many unique textures the canvas renders this frame. |
| XMask | How many draw calls come from masks.  A single mask can add as many as four extra draw calls. |
| XRT | How many draw calls come from render targets. |
| XBlnd | How many draw calls come from a blend mode change. |
| XSrgb | How many draw calls come from a change in Srgb write. This appears only for render targets (playing video, for example). |
| XMaxV | How many draw calls come from a render node needing more than 65536 vertices or 16384 quads. This is rare. It would take more than 16000 characters of text, for instance, to register a value. |
| XTex | How many draw calls happen once the shader's 16-texture maximum is reached. Cut these down with a texture atlas. For more, see [Using Texture Atlases](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-texture-atlases.md). |
