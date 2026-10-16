# Overrun Detection

<a id="source-overrun-detection"></a> <a id="source-overrun-detection-1"></a> <a id="source-prerequisites-and-limitations"></a> <a id="source-when-to-enable-overrun-detection"></a> <a id="source-enabling-overrun-detection"></a> <a id="source-using-overrun-detection"></a> <a id="source-source-code-location"></a>

Available as an experimental feature from Lumberyard version 1.21 onward, overrun detection surfaces corrupted memory right when the corruption takes place. If you suspect that memory corruption traces back to reads or writes outside of allocated memory, this feature can help you pin it down.

**Note**
Overrun detection mode works much like the Microsoft Debugging Tools for Windows [GFlags with full page heap verification]. The difference is that it works with the Lumberyard memory allocators and needs no recompile.

### Prerequisites and Limitations

Lumberyard's overrun detection feature carries the following prerequisites and limitations:
+ Your project has to be built and run for Windows PC in either a Debug or a Profile build.
+ The feature is only offered on platforms backed by the Windows API.
+ Only allocations routed through the [Lumberyard allocators](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/memory-allocators.md) gain overrun detection. Anything that goes through `new` or `malloc` skips overrun detection unless you overload those functions to route through the Lumberyard allocators.

### When to Enable Overrun Detection

Overwritten memory most often announces itself as a crash with no clear cause. Such crashes tend to land in some low-level system or structure — an `AZStd::` container, say — or inside the memory allocator itself. A memory overrun is not the same thing as running out of memory.

### Enabling Overrun Detection

A setting in your project's `Game.xml` file switches overrun detection on.

**To enable overrun detection**

1. Open the `lumberyard_version\dev\project_name\Config\Game.xml` file belonging to your project.

1. Flip `useOverrunDetection` from its default of `false` over to `true`, as the following example shows.

```
   <Class name="bool" field="useOverrunDetection" value="true" type="{A0CA880C-AFE4-43CB-926C-59AC48496112}"/> 
```

### Using Overrun Detection

Once overrun detection is on, debug your game the way you normally would. Bear the following in mind:
+ With overrun detection enabled, your game runs noticeably slower and consumes far more memory.
+ When a system reads or writes past allocated memory, the game crashes and gives you a call stack at the offending read or write. That kind of invalid read or write carries the usual `Exception thrown: invalid read/write` message toward the end of the output. If you don't see that message, the exception isn't a memory read/write bug.
+ Should the game lock up rather than crash, pause the debugger to find where it stalled.

**Note**
The detector doesn't always hand memory back after acquiring it from the operating system. Its memory footprint can therefore climb as play goes on, depending on the game. Running out of memory while the detector is active produces a crash in either `WindowsPlatformAllocator::ReserveBytes` or `WindowsPlatformAllocator::CommitBytes`.

### Source Code Location

The source code lives at `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Memory\OverrunDetectionAllocator.*`
