# Debugging Issues: Debugging Issues, Crash logging, Using Console Debug Views, Using DebugDraw Console Variables

<a id="source-debugging-issues"></a> <a id="source-debugging-issues-1"></a> <a id="source-crash-logging"></a> <a id="source-using-console-debug-views"></a> <a id="source-using-debugdraw-console-variables"></a>

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

To help you track down and resolve performance problems, Lumberyard ships with the following built-in debugging and profiling tools.
+ [Character skeleton debugging] – Debug character skeleton problems with the `p_draw_helpers` console variable.
+ [Cinematics debugging](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cinematics-debugging.md) – Debug cinematics issues.
+ [Mannequin debugging] – Debug Mannequin system issues.
+ [Particle debugging](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/particle-debugging.md) – Debug particles.
+ [Vegetation debugging](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/vegetation-debugging.md) – Debug vegetation objects.

**Topics**
+ [Crash logging](crash-logging.md)
+ [Using Console Debug Views](crash-logging.md)
+ `[Using the `sys_asserts` Console Variable (CVAR)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/debugging-using-asserts.md)`

### Crash logging

You can switch on logging and reporting for crashes in the Lumberyard Editor or in your Lumberyard game by changing the `sys_dump_type` console variable. How much crash detail you get back depends on the value you set:
+ `0` – Disable crash reporting.
+ `1` – Generate a stack trace on crash
+ `2` – Generate a stack trace and limited variable information.
+ `3` – Full crash dump of the stack trace, variable information, and all memory.

The crash logs land in the `Cache\project_name\platform\user\log\error.log` file.

Out of the box, a crash dump carries only the main thread's call stack. To capture stack traces from auxiliary threads as well, set the `sys_dump_aux_threads` console variable to `1`.

### Using Console Debug Views

While you're in gameplay mode (**Ctrl+G**), the viewport window shows debugging information by default. Toggle that information on or off with the tilde (**~**) key. The console variables and values below produce viewport viewing modes that come in handy for debugging.
+ `e_Camerafreeze 1` – Locks the camera in place so you can inspect what it renders and what gets occluded from its vantage point. Handy as well for working out object culling and LOD problems.
+ `e_DefaultMaterial 1` – Coats every surface in the level with one plain, flat, gray material.
+ `e_memoryProfiling 1` – Puts onscreen readouts of the GPU memory consumed by textures and buffers.
Illustration: Using the e_memoryProfiling console variable to display VRAM usage. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/debugging-intro.md)).
+ `e_TerrainBBoxes` – Draws the bounding boxes of the terrain.
+ `p_debug_joints 1` – Reports each object's mass in kilograms along with the joint tied to it. Seeing the joints first requires `p_draw_helpers 1` to be on.
+ `p_draw_helpers 1` – Draws the physics proxy meshes on top of the render geometry.
+ `r_DisplayInfo 0` – Turns the debugging text off.
+ `r_DisplayInfo 1 | 2 | 3 | 4` – Turns on debugging text at differing levels of detail. It reports memory use, frame rate, triangle count, visible light sources, and draw-call count. A value of `2` shows fuller detail; a value of `3` shows only frames per second (FPS) and frame time in milliseconds.
+ `r_wireframe 1 | 2` – A value of `1` renders the level as wireframe; a value of `2` renders it in vertex mode. Either way, hidden objects are included.
+ `r_ShowLines 2` – Lays the wireframe over only the front-facing geometry. Whatever sits behind that geometry goes unrendered.
+ `r_TexBindMode 6` – Coats every surface in the level with a plain, flat, gray material that carries normal-map information.

### Using DebugDraw Console Variables

To surface information about your level, use the following console variables and values.
+ `e_DebugDrawLodMinTriangles 1000` – Skips the debug text on any object holding fewer than 1000 triangles.
+ `e_DebugDraw 1` – Shows the name of the `.cgf` in use, the polycount, and the LOD.
+ `e_DebugDraw 2` – Displays a color-coded polygon count.
+ `e_DebugDraw 3` – Displays a color-coded LOD count. Flashing color indicates a single LOD.
+ `e_DebugDraw 4` – Displays object texture memory usage.
+ `e_DebugDraw 5` – Displays a color-coded number of render materials.
+ `e_DebugDraw 6` – Displays ambient color.
+ `e_DebugDraw 7` – Display triangle count, number of render materials, and texture memory.
+ `e_DebugDraw 8` – Displays RenderWorld statistics (with view cones).
+ `e_DebugDraw 9` – Displays RenderWorld statistics (with view cones without lights).
+ `e_DebugDraw 10` – Displays render geometry with simple lines and triangles.
+ `e_DebugDraw 11` – Displays render occlusion geometry.
+ `e_DebugDraw 12` – Displays render occlusion geometry without render geometry.
+ `e_DebugDraw 13` – Displays occlusion amount (used during AO computations).
+ `e_DebugDraw 15` – Displays helpers.
+ `e_DebugDraw 16` – Displays debug gun.
+ `e_DebugDraw 17` – Displays streaming information (buffer sizes).
+ `e_DebugDraw 18` – Displays streaming information (required streaming speed).
+ `e_DebugDraw 19` – Displays physics proxy triangle count.
+ `e_DebugDraw 20` – Displays object instant texture memory usage.
+ `e_DebugDraw 21` – Displays animated object distance to camera.
+ `e_DebugDraw 22` – Display object's current LOD vertex count.
+ `e_DebugDraw 23` – Display object in red if it is casting a shadow.
+ `e_DebugDraw 24` – Display objects with 0 LOD with red text.
+ `e_DebugDraw 25` – Display objects with 0 LOD with red text and objects with 1 LOD with blue text.
