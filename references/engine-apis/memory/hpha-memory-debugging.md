# HPHA Memory Debugging

<a id="source-hpha-memory-debugging-overrun-detection-modifying-project-settings-for-mobile-device-games"></a> <a id="source-overview"></a> <a id="source-hpha-memory-debugging"></a> <a id="source-hpha-memory-debugging-1"></a> <a id="source-enabling-hpha-memory-debugging"></a> <a id="source-characteristics-and-limitations"></a> <a id="source-how-memory-debugging-works"></a> <a id="source-allocations"></a> <a id="source-deallocations"></a> <a id="source-reallocations"></a> <a id="source-reallocation-to-a-new-block"></a> <a id="source-reallocation-to-an-existing-block"></a>

Starting with Lumberyard 1.16, the HPHA memory allocator ships with debugging features that surface and trace the kinds of memory bugs that show up most often.

### Enabling HPHA Memory Debugging

These features ship turned off by default so that performance is not affected.

**To enable HPHA memory debugging**

1. Inside the `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Memory\HphaSchema.cpp` file, remove the comment markers from this line:

```
   #define DEBUG_ALLOCATOR
```

1. Save the file.

1. Build in debug mode. See [Building Lumberyard projects](../../projects/building-lumberyard-projects.md) for the full procedure.

### Characteristics and Limitations

The HPHA debugger is a tool for locating memory problems rather than a guarantee that none remain — some limitations apply. Keep these points in mind while you rely on its debugging features:
+ Allocations have to pass through the HPHA allocator for the debugger to see them. Anything handed out by a different allocator, such as a `PoolAllocator`, falls outside HPHA memory debugging.
+ When a memory problem is found, most of the HPHA features raise an assert. Where it can, the debugger emits a stack trace pointing at the site of the allocation. That trace goes to the debugger output instead of the log, which lets Visual Studio pick it up. As a result you can double-click the trace and jump straight to the matching file and line.
+ A few classes of memory problem are not yet covered by the HPHA debugger:
  + Buffer underflows.
  + Overflows that land "far" out. Lumberyard watches for changes within 16 bytes past the memory block when checking for overflows. An overflow that writes at byte 17 slips past detection.
+ Rather than tearing down objects on exit, Lumberyard shuts down by ending the application outright. Since it leans on the operating system to reclaim memory, it has no way to catch problems tied to shutdown or to object destruction. The recommended path for reproducing, isolating, and debugging that category of bug is unit tests.

### How Memory Debugging Works

Certain debugging features catch problems at the moment an allocation is freed, while others catch them when the HPHA allocator itself is torn down. The mechanism is a set of debug records held for every allocation. On each request or return of memory, the debugger checks that allocation or deallocation against the records. Where it spots anomalies, it enforces its rules through asserts. The sections that follow walk through which asserts fire for each kind of memory operation.

### Allocations

On a memory allocation, the debugger does the following:
+ Should an earlier allocation already hold the same pointer, the debugger asserts and prints that earlier allocation's stack trace. The usual cause is a process clobbering the memory the allocator uses for its tracking structures. Since the allocator places its bookkeeping near the blocks it hands out, an overflow or underflow in a neighboring block can corrupt the memory HPHA relies on for tracking. When that happens, HPHA may treat an in-use block as "unused".
+ Writes a [quiet NaN] (qNaN) pattern (`0xFF, 0xC0, 0xC0, 0xFF`) across the memory. That helps surface particular uses of uninitialized memory and catches most — though not every — case. See [Deallocations](hpha-memory-debugging.md) for more on the qNaN pattern.

### Deallocations

On a memory deallocation, the debugger does the following:
+ Raises an assert when the debug record can't be located. Causes include double frees or freeing an invalid pointer.
+ Raises an assert when a guard is invalid. Every allocation tacks on an extra 16 bytes ("the guard") past its end. For instance, a 40-byte request gets 56 bytes assigned, with 16 reserved for the guard. Those 16 bytes are filled with random values that memory debugging also stores in the debug record. At deallocation time, the 16 bytes are compared against the copy in the debug record. A mismatch makes the debugger assert. That assert generally points to a memory overflow — writing past the requested size.

**Note**
This check can't catch a case where the overflow happens to write the very same random bytes, or one that writes past the 16-byte guard.
+ Raises an assert when the freed size differs from the allocated size. The requested size is recorded at allocation; if a different size is freed, something went wrong during deallocation.
+ Rewrites the freed memory with the qNaN pattern. That makes use-after-free easier to spot. Without it, the freed contents usually linger until some other code reuses the memory; filling the freed region with qNaN flushes out that anomalous access sooner.

### Reallocations

Depending on whether contiguous memory is on hand, a reallocation either grabs a new block or reuses the existing one.

#### Reallocation to a New Block

A new block is used when contiguous memory isn't available. In that case the debugger does the following:
+ Raises an assert when the prior allocation can't be found. Ordinarily the prior allocation is still around — the allocator makes a fresh allocation at a new address and copies the old contents into it. If the old pointer isn't in the debug records, the debugger asserts.
+ Raises an assert when the prior allocation's guard is invalid. For background on guards, see [Deallocations](hpha-memory-debugging.md).
+ Raises an assert when an earlier allocation shares the new allocation's address. See [Allocations](hpha-memory-debugging.md) for details.
+ Writes the qNaN pattern into the new allocation. The old block gets copied over, so whatever is left unused in the new allocation should still carry the qNaN pattern.

#### Reallocation to an Existing Block

When contiguous memory is on hand, the existing block's pointer is reused. The debugger does the following:
+ Raises an assert when the allocation can't be found.
+ Raises an assert when the prior allocation's guard is invalid. For background on guards, see [Deallocations](hpha-memory-debugging.md).
+ Refreshes the debug record stack.
+ Writes a new guard, since the size has changed.
