# Using the Profiler for CPU Usage: Controlling the Display

<a id="source-controlling-the-display"></a>

The toolbar gives you control over how the captured CPU data is presented:

Illustration: CPU graph toolbar ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-cpu.md)).

**Hide Selected**
Hides the graph for whichever rows are selected in the tree view.

**Show Selected**
Shows the graph for whichever rows are selected in the tree view.

**Hide All**
Hides the graph for every row in the tree view.

**Show All**
Shows the graphs for every row in the tree view.

**Invert**
Shows graphs for the tree-view rows that are currently hidden and hides those that are currently showing.

**Expand Tree**
Opens up every row in the tree-view hierarchy.

More options sit on the toolbar's right side:

Illustration: CPU graph toolbar, right ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-cpu.md)).

**All Threads**
The thread selector decides which threads show up in the tree view and the graph:

Illustration: Thread selector ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-cpu.md)).

**Incl. Time**
This selector sets what the displayed time means.

Illustration: Time selector ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-cpu.md)).
+ **Incl. Time** – (Inclusive time) The time spent in this function inclusively.
+ **Excl. Time** – (Exclusive time) The time spent in this function exclusively.
+ **Calls** – The number of times this function was called in the frame.
+ **Acc. Time** – (Accumulated time) The total amount of time spent in this function up to the frame being analyzed.
+ **Acc. Calls** – (Accumulated calls) – The total number of times this function was called up to the frame being analyzed.

***&lt;number&gt;* Frames**
This selector sets how many frames of history the graph shows:

Illustration: Frame count selector ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-cpu.md)).

**Delta**
An unused option.

**Autozoom**
While on, holds the graph at roughly the same zoom level (the number of frames shown) as the graph updates.

**Flat View**
Collapses the tree of function calls (strips out the hierarchical indentation), as shown here:

Illustration: Flat View ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-cpu.md)).


Prerequisites: [owning command, object or section context](understanding-the-tree-view.md).
