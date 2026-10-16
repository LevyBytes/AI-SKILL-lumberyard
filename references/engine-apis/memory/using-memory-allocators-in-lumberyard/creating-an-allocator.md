# Using Memory Allocators in Lumberyard: Creating an Allocator, Using Your Own Allocators from Containers, Child Allocator Example

<a id="source-creating-an-allocator"></a> <a id="source-using-your-own-allocators-from-containers"></a> <a id="source-child-allocator-example"></a>

We suggest that every Lumberyard gem or logical subsystem create a `ChildAllocator` so the memory it allocates is tagged properly. Doing so makes budgeting resource usage — and getting a holistic view of it — easier.

If you decide to write your own schema, keep in mind that caching large chunks of memory can be trouble. That kind of caching can hold back other systems from adapting to fit your game's content. Unless you have particular requirements, we recommend creating a `ChildAllocator` that ultimately defers to the `SystemAllocator`. A `ChildAllocator` keeps your memory as recoverable and reusable as it can be.

Before Lumberyard version 1.16, the usual way to make a new allocator was to inherit from `SystemAllocator`. That approach builds a wholly separate free list of memory usage, which leaves memory scattered across disparate caches. Most of the time you're better off using the inheritance `ChildAllocator<SystemAllocator>`, which also makes swapping the base class of your custom allocator trivial.

**To create an allocator**

1. Pick a schema to use, write a custom schema, or pick an existing allocator you want to modify. For more, see [AZ Allocator Schemas](manually-allocating-memory.md).

1. Inherit from `AllocatorBase`<*your_schema*> to build your `Allocator` class.

1. Add `AZ_TYPE_INFO` so that `AllocatorInstance<>` can manage your type properly.

### Using Your Own Allocators from Containers

To use your own allocator from a container, wrap it in `AZ::AZStdAlloc`, as the example below shows.

```
AZStd::vector<MyClass, AZ::AZStdAlloc<CustomAllocator>>
```

### Child Allocator Example

The code example below adds a custom allocator for the [Script Canvas gem](../../../scripting/script-canvas/script-canvas-gem.md).

**Example**


Prerequisites: [owning command, object or section context](manually-allocating-memory.md).
