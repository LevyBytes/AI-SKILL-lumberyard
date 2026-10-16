# Using the Profiler for CPU Usage: Using the Profiler for CPU Usage, Understanding the Tree View

<a id="source-using-the-profiler-for-cpu-usage"></a> <a id="source-using-the-profiler-for-cpu-usage-1"></a> <a id="source-understanding-the-tree-view"></a>

****
As a preview release, Profiler remains open to change.

The CPU profiler collects statistics on how long a function or method ran, the number of times it ran, what called it, and the share of a frame it consumed. You can roll this up into a systemwide picture of usage, or zero in on individual systems by filtering for particular threads.

**To use the CPU profiler**

1. Open the CPU profiler's detail view by clicking the **Detailed Profiling Information** icon on the **CPU** profiler instance.
Illustration: CPU details icon ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-cpu.md)).

The CPU details view is built from a CPU-usage graph, a toolbar, and a per-frame tree of the calls that were made. Every call in the tree view matches the color of its corresponding line on the graph:
Illustration: CPU details view ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-cpu.md)).

1. Rest your mouse on a graph line to identify the call it stands for and to read the graph's specific value near the cursor.
Illustration: Using the CPU graph ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-cpu.md)).

1. Double-click a tree row to toggle that row's line graph on or off.
Illustration: Double-click a row to show or hide its graph ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/profiler-cpu.md)).

### Understanding the Tree View

A call hierarchy of profiler log points (known as *hooks*) is what the CPU profiler tree view shows. When a profiler hook stays active during another call, it appears nested under the first one. The hooks behave like a stack: whichever hook was pushed last becomes the parent of the hook pushed before it. The tree view carries the following information:

**Function**
The declaration of the function in which this profiler data point originated.

**Comment**
A message you define yourself to tell apart distinct events occurring within one function.

**Excl. Time (Micro)**
(Exclusive time) Microseconds spent inside this function alone, leaving out any functions it calls.

**Incl. Time (Micro)**
(Inclusive time) Microseconds spent inside this function together with the functions it calls.

**Excl. Pct**
(Exclusive percent) Exclusive time given as a share of the whole run time.

**Incl. Pct**
(Inclusive percent) Inclusive time given as a share of the whole run time.

**Calls**
The number of calls to this function.

**Child Time (Micro)**
The time, in microseconds, that functions that were called by this function took to execute.

**Total Time (Micro)**
A running total of the time, in microseconds, that was spent inside of this function.

**Child Calls**
How many functions this function called.

**Total Calls**
The running total of how many times this function was called.

**Thread ID**
The thread on which this function was executed
