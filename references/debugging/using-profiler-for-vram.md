# Using Profiler for VRAM

<a id="source-using-profiler-for-vram"></a> <a id="source-using-profiler-for-vram-1"></a> <a id="source-notes"></a> <a id="source-understanding-the-captured-data"></a> <a id="source-inspecting-the-data"></a> <a id="source-negative-vram-allocation-sizes"></a> <a id="source-why-some-textures-are-not-reported-in-the-csv-file"></a>

****
A preview release, Profiler can change going forward.

The video memory profiler (VRAM profiler) helps you pinpoint which resources weigh most heavily on your game's runtime VRAM usage.

The VRAM profiler logs how much video memory a game consumes, including the count of memory allocations and deallocations over the capture. That last figure is handy for hunting down rendering performance bottlenecks.

That same memory usage data from the VRAM profiler also helps you establish the floor for your game's PC GPU (graphics processing unit) memory, or gauge whether a console or mobile device would run your game out of memory.

**Topics**
+ [Notes](using-profiler-for-vram.md)
+ [Understanding the Captured Data](using-profiler-for-vram.md)
+ [Inspecting the Data](using-profiler-for-vram.md)

### Notes

These are the traits of the VRAM profiler:
+ The VRAM profiler offers neither a graph view nor a tree view.
+ `.csv` is the lone export format it supports. For steps on saving Profiler data to a `.csv` file, see [Exporting Data](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-using.md#profiler-exporting-data).
+ Because Lumberyard runs several memory pooling schemes, the VRAM actually allocated runs a little above what's reported.

### Understanding the Captured Data

Here's how your saved `.csv` file looks once opened in a spreadsheet application:

Illustration: Captured data ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-vram.md)).

The capture essentially holds two tables: an overview of memory allocation and usage (split between texture and buffer assets), plus a list of resources paired with the VRAM each one was allocated during the capture.

A breakdown of each heading follows.

**Category**
Names the allocation type:
+  **Texture** – Covers texture assets, dynamically generated textures, and frame buffers.
+  **Buffer** – Spans constant buffers, vertex and index buffers, plus the rest of the runtime buffers.

**Number of Allocations**
The count of allocation events logged. At the capture's start, every active allocation is reported to the profiler as the starting figure. Subsequent allocations or deallocations raise or lower that count.

**Memory Usage**
The total VRAM used, in bytes.

**Resource Name**
The allocated resource's name and full path. A name lacking a path generally signals a runtime engine resource.

**VRAM Allocation Size**
The allocation's size, in bytes.

### Inspecting the Data

The data lands unordered when you first open the spreadsheet. Sort it using a spreadsheet application:

Illustration: Custom sort ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-vram.md)).

To zero in fast on the biggest offending assets or runtime resources, sort **VRAM Allocation Size** in descending order, or **Resource Name** from A to Z:

Illustration: VRAM sort descending ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-vram.md)).

### Negative VRAM Allocation Sizes

A few fields can carry a negative **VRAM Allocation Size**, like the one below:

Illustration: Negative VRAM allocation size ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-vram.md)).

These telling entries mean a VRAM deallocation happened during the capture. A heavy run of deallocation entries over a brief window may point to a serious performance drop in your game. For better performance on every operating system, keep idle per-frame VRAM allocations and deallocations to a minimum.

### Why Some Textures Are Not Reported in the .csv File

Lots of allocations called `StreamingTexturePool`, or entries like `$TexturePool_9_0000000002C59248`, indicate the texture streaming system is running. Out of the box, that system places every texture across a mix of cached texture pools. What the VRAM profiler reports is the size of the active streaming pools, not the names of the actual texture assets. To get the names and sizes of the allocated, loaded textures, set `r_TexturesStreaming=0` in your system configuration file and run another capture. Doing so switches the texture streaming system off so the genuine texture allocation sizes are reported.

**Note**
Here it's wise to run two captures: one with `r_TexturesStreaming` on and one with it off. With texture streaming on, evicting textures and pulling in lower-resolution mipmap levels keeps your VRAM usage down. Memory reporting is more accurate with texture streaming on, but turning it off gives you a far clearer look at your worst-case memory usage.
