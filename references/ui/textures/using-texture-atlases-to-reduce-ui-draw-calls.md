# Using Texture Atlases to Reduce UI Draw Calls: Using Texture Atlases to Reduce UI Draw Calls

<a id="source-using-texture-atlases-to-reduce-ui-draw-calls"></a> <a id="source-using-texture-atlases-to-reduce-ui-draw-calls-1"></a>

A single draw call from the UI shader can merge as many as 16 textures. Once you go past that ceiling, texture atlases let you bring the draw-call count back down.

Choosing which textures belong in an atlas breaks into two parts:

1. Identify the canvases whose draw calls texture atlases could trim.

1. Decide which textures go into which atlases.

The Lumberyard Editor console is where you collect the data behind those decisions.

**To determine the textures to add to a texture atlas**

1. Within the Lumberyard Editor console, set the `ui_DisplayDrawCallData` console variable to **1** so draw call information appears for every loaded canvas, as shown below.

```
   ui_DisplayDrawCallData 1
```

1. Look at the final **XTex** column in the draw call information. The **XTex** column counts the draw calls that occur once the shader's 16-texture ceiling is hit. A texture atlas brings that count down.

1. Within the Lumberyard Editor console, run the `ui_ReportDrawCalls` console command, which writes a draw-call report for every active canvas to a text file.

1. Open the `lumberyard_version\dev\Cache\your_project_name\pc\user\log\LyShine\drawcallreport.txt` log file.

1. At the bottom of the report, read these two sections to work out which textures to atlas.

```
   --------------------------------------------------------------------------------------------
   Textures used on multiple canvases that are causing extra draw calls
   --------------------------------------------------------------------------------------------
```

```
   --------------------------------------------------------------------------------------------
   Per canvas report of textures used on only that canvas that are causing extra draw calls
   --------------------------------------------------------------------------------------------
```

1. As you decide which textures to atlas, weigh these points:
   + An atlas only cuts draw calls when its textures appear on screen together. So, to reduce draw calls, group textures that share screen time into the same atlas.

For instance, say you have texture sets A and B. Set A's textures appear in one screen state and set B's in another. Here, put set A into one atlas and set B into a separate one.
   + An atlas defaults to a maximum size of `4096x4096`.

Since that caps how many textures fit in one atlas, it's good practice to have the UI load several separate atlases.

For more on the `ui_DisplayDrawCallData` and `ui_ReportDrawCalls` commands, see [Debugging UI Canvases](../canvases/debugging-ui-canvases/ui-display-canvas-data.md).
