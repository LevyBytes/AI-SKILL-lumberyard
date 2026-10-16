# Working with Substances: Console Variables for Substances

<a id="source-console-variables-for-substances"></a>

To govern how the CPU and memory handle Substances, set the CVars below in your `system_windows_pc.cfg` file or `editor.cfg` file.

**`substance_engineLibrary`**
Moves substance work off the CPU and onto the GPU, which opens the door to higher-resolution texture output. Picks which engine the substance plugin loads. Possible values are PC: [`sse2`|`d3d10`|`d3d11`]. By default it's `sse2`, meaning the CPU.

**`substance_commitRenderOptions`**
Commits CPU and memory changes on the spot rather than deferring them to the following render call.

**`substance_coreCount`**
Dictates the number of CPU cores devoted to Substance rendering. Set it to `32` to grab every core. The setting carries weight only with CPU-based engines.

**`substance_memoryBudget`**
Sets, in megabytes, how much memory Substance rendering uses. The default is 512.


Prerequisites: [owning Working with Substances context](creating-substances-for-lumberyard.md).
