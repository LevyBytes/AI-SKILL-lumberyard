# Debugging UI Canvases: ui_DisplayElemBounds, ui_DisplayTextureData, ui_ReportDrawCalls

<a id="source-ui_displayelembounds"></a> <a id="source-ui_displaytexturedata"></a> <a id="source-ui_reportdrawcalls"></a>

This console command lays an overlay on the screen showing the rectangles of elements. Out of the box it draws the rectangular bounds of every UI element on each enabled UI canvas.

When several UI canvases are enabled and you'd rather see the bounds for just one, use the `ui_DisplayElemBoundsCanvasIndex` console variable. Set `ui_DisplayElemBoundsCanvasIndex` to the index of the canvas whose bounds you want shown. To look up the index of an enabled canvas, run `ui_DisplayCanvasData 2`.

The example below shows the rectangular bounds of nested scrollboxes.

### ui_DisplayTextureData

Shows which textures the UI is using.

The readout lists the dimensions, data size, texture format, and pathname of every texture the UI system touches in the current frame. Textures are ordered from largest to smallest by memory usage.

The example below shows data for 13 unique textures in the current frame.

### ui_ReportDrawCalls

Writes a draw-call report to a log file.

The command's output names where the log file lives, as the example below shows.

That log file is written to `lumberyard_version\dev\Cache\project_name\pc\user\log\LyShine\drawcallreport.txt`.

The log file enumerates every draw call for each enabled canvas. It can help you figure out how to bring the draw-call count down.

For more, see [Using Texture Atlases to Reduce UI Draw Calls](../../textures/using-texture-atlases-to-reduce-ui-draw-calls.md).


Prerequisites: [owning Debugging UI Canvases context](ui-display-canvas-data.md).
