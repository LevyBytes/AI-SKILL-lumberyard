# Using Memory Allocators in Lumberyard

<a id="source-using-memory-allocators-in-lumberyard-code-example-automatic-unreflection-of-module-classes"></a> <a id="source-overview"></a> <a id="source-using-memory-allocators-in-lumberyard"></a> <a id="source-using-memory-allocators-in-lumberyard-1"></a> <a id="source-manually-allocating-memory"></a> <a id="source-az-memory-allocators"></a> <a id="source-applying-allocators-to-your-classes"></a> <a id="source-az-allocator-schemas"></a>

How memory gets allocated is decided by Lumberyard's memory management system. In Lumberyard version 1.16, that system was refactored so every memory allocation runs through a single pipeline and can be tracked. That makes pinpointing memory leaks — or tuning memory usage to lift game performance — faster and easier. The gain matters most for mobile and console titles, where memory is usually tighter than on PC.

Lumberyard supports all the well-known memory allocation schemes. You can lean on Lumberyard's allocators to categorize allocations or to keep similar allocations together, improving locality or cutting fragmentation.

**Note**
For C++ best practices on managing memory in Lumberyard, see [Memory Management](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cpp-best-practices-lumberyard-memory-management.md).

**Topics**
+ [Manually Allocating Memory](manually-allocating-memory.md)
+ [AZ Memory Allocators](manually-allocating-memory.md)
+ [Applying Allocators to Your Classes](manually-allocating-memory.md)
+ [AZ Allocator Schemas](manually-allocating-memory.md)
+ [Creating an Allocator](creating-an-allocator.md)
+ [Static Initialization](child-allocator-lifecycle.md)
+ [Legacy Memory Management](child-allocator-lifecycle.md)
+ [Code Example: Automatic Unreflection of Module Classes](../../reflection-and-serialization/code-example-automatic-unreflection-of-module-classes/overview.md)
+ [HPHA Memory Debugging](../hpha-memory-debugging.md)
+ [Overrun Detection](../overrun-detection.md)

### Manually Allocating Memory

Lumberyard relies on the memory allocation functions below. The source code lives in the `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Memory\` directory.

| Lumberyard function | Replaces | Forms and behavior |
| --- | --- | --- |
| `aznew` | `operator new` | Use in place of `new T()`. With `AZCORE_ENABLE_MEMORY_TRACKING` defined, it uses the bound allocator and records tracking information for `T`. There is no `azdelete`; the built-in operator delete is enough. |
| `azmalloc` | `malloc` | `azmalloc(size, [alignment])` allocates from the `SystemAllocator`. `azmalloc(size, alignment, Allocator, [allocationName])` allocates from the given allocator; `allocationName` optionally names the allocation. |
| `azcalloc` | `calloc` | `azcalloc(size, [alignment])` allocates zero-filled memory from the `SystemAllocator`. `azcalloc(size, alignment, Allocator, [allocationName])` does the same from the given allocator, with an optional allocation name. |
| `azrealloc` | `realloc` | `azrealloc(ptr, size)` reallocates from the `SystemAllocator`. `azrealloc(ptr, size, Allocator, [allocationName])` reallocates from the given allocator, with an optional allocation name. |
| `azfree` | `free` | `azfree(ptr)` returns memory to the `SystemAllocator`. `azfree(ptr, Allocator)` returns it to the given allocator. |
| `azcreate` | `new` with allocator | `azcreate(T, [params])` allocates from the `SystemAllocator` and forwards the optional constructor arguments, enclosed in () or {}. `azcreate(T, params, Allocator, [allocationName])` allocates from the given allocator, with an optional allocation name. |
| `azdestroy` | `operator delete` with allocator | Destroys an object; pair it only with `azcreate`. `azdestroy(T*)` runs the destructor and returns the memory to the `SystemAllocator`. `azdestroy(T*, Allocator)` runs the destructor and returns the memory to the given allocator. |

### AZ Memory Allocators

The diagram below lays out the hierarchy of AZ memory allocators.

Illustration: AZ memory allocator hierarchy ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/memory-allocators.md)).
+ **`OSAllocator`** – Acts as the gateway to operating system memory; reach for it when you need allocations made straight on the C heap from the OS. It comes up about as early as possible inside `main()` and is the last thing released, right before the return. Skip creating `OSAllocator` yourself and the `SystemAllocator` will create it on demand.

To allocate memory, `OSAllocator` issues system calls, and those calls go neither recorded nor tracked. When other allocators need memory from the OS, they go through `OSAllocator`. For data debugging, drillers and memory tracking tools can tap `OSAllocator` as well.
+ **`BestFitExternalMapAllocator`** – Relies on external maps to hold memory tracking information for uncached memory.
+ **`SystemAllocator`** – Within the AZ memory library, this serves as the all-purpose allocator. It's a singleton like the rest, except it must come up first and be torn down last. For their own internal allocations, all the other allocators defer to `SystemAllocator`.
+ **`LegacyAllocator`** – Manages legacy memory allocations. For more, see [Legacy Memory Management](child-allocator-lifecycle.md).
+ **`PoolAllocator`** – Carries out extremely fast small-object memory allocations. `PoolAllocator` can hand out sizes within a range bounded by `m_minAllocationSize` and `m_maxPoolSize`.
**Note**
`PoolAllocator` isn't thread safe. When you need a thread-safe version, reach for `ThreadPoolAllocator,` or inherit from `ThreadPoolBase` and write custom code to manage the synchronization.
+ **`ThreadPoolAllocator`** – A thread-safe pool allocator. To build your own thread pool heap, inherit from `ThreadPoolBase`, since Lumberyard expects a unique static variable for the allocator type.

### Applying Allocators to Your Classes

To attach an allocator to your class, use the `AZ_CLASS_ALLOCATOR` macro inside your class or call `AZ::AllocatorInstance`<*some_allocator*> directly.

AZCore depends on `AZ_CLASS_ALLOCATOR` to name the class's default allocator, or on explicit `azcreate` and `azdestroy` calls that carry the allocator in their signature.
+ When your class doesn't implement `AZ_CLASS_ALLOCATOR` and you call `new` or `delete`, those calls fall through to the global `operator new` or `operator delete`.
+ When your class doesn't implement `AZ_CLASS_ALLOCATOR` and you call `aznew`, you have to provide a `new` operator matching the `aznew` call signature.

### AZ Allocator Schemas

Each allocator typically implements the `IAllocator` interface and leans on a schema to carry out the allocation algorithms and bookkeeping. That arrangement lets the same schema serve in multiple allocators.

**Allocator Schemas**

| Schema | Description |
| --- | --- |
| AZ::HphaSchema | The schema to favor. For the small allocations it uses a small-block allocator, while large ones go through a [red-black tree], which together give dependable general purpose performance. When you can't decide which schema fits, pick this one.  `HphaSchema` builds on Dimitar Lazarov's "High Performance Heap Allocator" (Game Programming Gems 7, Charles River Media, 2008, pp. 15–23). |
| AZ::HeapSchema | Uses `nedmalloc` under the hood. Since `nedmalloc` employs thread caches to speed up memory re-use, `HeapSchema` can pay off for heavy allocation work across multiple threads. |
| AZ::BestFitExternalSchema | A best-fit scheme whose bookkeeping lives in an external map, kept clear of the memory under management. With the tracking node held outside the main chunk, Lumberyard is free to use this allocator on uncached memory. GPU resource management is where it shines — textures, constant buffers, and compute buffers, for example. |
| AZ::ChildAllocatorSchema | A pass-through schema that forwards to a different allocator. Reach for it when you want a fresh allocator layered over an existing one like `SystemAllocator`. Every gem or logical subsystem can stand up a child allocator of its own, which keeps the memory it allocates properly tagged. For more, see [Creating an Allocator](creating-an-allocator.md). |
| AZ::PoolSchema | A purpose-built schema whose small-block allocator handles small allocations that churn at high throughput. It generally pools objects, trading some extra memory for the benefit.  `PoolSchema` isn't thread safe. When you need a thread-safe version, reach for `ThreadPoolSchema` or write custom code to manage the synchronization. |
| AZ::ThreadPoolSchema | A thread-safe pool schema that leans on thread local storage to give each thread its own small-block allocator.  Since the thread pool allocator sets up a distinct pool per thread, its memory footprint runs a bit higher, fixed pool sizes most of all. |
