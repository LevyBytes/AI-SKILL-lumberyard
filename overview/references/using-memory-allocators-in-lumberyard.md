# Using Memory Allocators In Lumberyard, Code Example Automatic Unreflection Of Module Classes

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using Memory Allocators in Lumberyard; Code Example: Automatic Unreflection of Module Classes.

## Using Memory Allocators in Lumberyard

### Using Memory Allocators in Lumberyard

How memory gets allocated is decided by Lumberyard's memory management system. In Lumberyard version 1.16, that system was refactored so every memory allocation runs through a single pipeline and can be tracked. That makes pinpointing memory leaks — or tuning memory usage to lift game performance — faster and easier. The gain matters most for mobile and console titles, where memory is usually tighter than on PC.

Lumberyard supports all the well-known memory allocation schemes. You can lean on Lumberyard's allocators to categorize allocations or to keep similar allocations together, improving locality or cutting fragmentation.

**Note**
For C++ best practices on managing memory in Lumberyard, see [Memory Management](cpp-best-practices-lumberyard-memory-management.md).

**Topics**
+ [Manually Allocating Memory](#memory-allocators-manually-allocating-memory)
+ [AZ Memory Allocators](#memory-allocators-az-memory-allocators)
+ [Applying Allocators to Your Classes](#memory-allocators-applying-allocators-to-your-classes)
+ [AZ Allocator Schemas](#memory-allocators-az-allocator-schemas)
+ [Creating an Allocator](#memory-allocators-creating-an-allocator)
+ [Static Initialization](#memory-allocators-static-initialization)
+ [Legacy Memory Management](#memory-allocators-legacy-memory-management)
+ [Code Example: Automatic Unreflection of Module Classes](memory-allocators-example-auto-unreflect.md)
+ [HPHA Memory Debugging](memory-management-debugging-hpha.md)
+ [Overrun Detection](memory-management-overrun-detection.md)

### Manually Allocating Memory

Lumberyard relies on the memory allocation functions below. The source code lives in the `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Memory\` directory.

****
[[See the AWS documentation website for more details]]

### AZ Memory Allocators

The diagram below lays out the hierarchy of AZ memory allocators.

![[AZ memory allocator hierarchy]]
+ **`OSAllocator`** – Acts as the gateway to operating system memory; reach for it when you need allocations made straight on the C heap from the OS. It comes up about as early as possible inside `main()` and is the last thing released, right before the return. Skip creating `OSAllocator` yourself and the `SystemAllocator` will create it on demand.

To allocate memory, `OSAllocator` issues system calls, and those calls go neither recorded nor tracked. When other allocators need memory from the OS, they go through `OSAllocator`. For data debugging, drillers and memory tracking tools can tap `OSAllocator` as well.
+ **`BestFitExternalMapAllocator`** – Relies on external maps to hold memory tracking information for uncached memory.
+ **`SystemAllocator`** – Within the AZ memory library, this serves as the all-purpose allocator. It's a singleton like the rest, except it must come up first and be torn down last. For their own internal allocations, all the other allocators defer to `SystemAllocator`.
+ **`LegacyAllocator`** – Manages legacy memory allocations. For more, see [Legacy Memory Management](#memory-allocators-legacy-memory-management).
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
| AZ::ChildAllocatorSchema | A pass-through schema that forwards to a different allocator. Reach for it when you want a fresh allocator layered over an existing one like `SystemAllocator`. Every gem or logical subsystem can stand up a child allocator of its own, which keeps the memory it allocates properly tagged. For more, see [Creating an Allocator](#memory-allocators-creating-an-allocator). |
| AZ::PoolSchema | A purpose-built schema whose small-block allocator handles small allocations that churn at high throughput. It generally pools objects, trading some extra memory for the benefit.  `PoolSchema` isn't thread safe. When you need a thread-safe version, reach for `ThreadPoolSchema` or write custom code to manage the synchronization. |
| AZ::ThreadPoolSchema | A thread-safe pool schema that leans on thread local storage to give each thread its own small-block allocator.  Since the thread pool allocator sets up a distinct pool per thread, its memory footprint runs a bit higher, fixed pool sizes most of all. |

### Creating an Allocator

We suggest that every Lumberyard gem or logical subsystem create a `ChildAllocator` so the memory it allocates is tagged properly. Doing so makes budgeting resource usage — and getting a holistic view of it — easier.

If you decide to write your own schema, keep in mind that caching large chunks of memory can be trouble. That kind of caching can hold back other systems from adapting to fit your game's content. Unless you have particular requirements, we recommend creating a `ChildAllocator` that ultimately defers to the `SystemAllocator`. A `ChildAllocator` keeps your memory as recoverable and reusable as it can be.

Before Lumberyard version 1.16, the usual way to make a new allocator was to inherit from `SystemAllocator`. That approach builds a wholly separate free list of memory usage, which leaves memory scattered across disparate caches. Most of the time you're better off using the inheritance `ChildAllocator<SystemAllocator>`, which also makes swapping the base class of your custom allocator trivial.

**To create an allocator**

1. Pick a schema to use, write a custom schema, or pick an existing allocator you want to modify. For more, see [AZ Allocator Schemas](#memory-allocators-az-allocator-schemas).

1. Inherit from `AllocatorBase`<*your_schema*> to build your `Allocator` class.

1. Add `AZ_TYPE_INFO` so that `AllocatorInstance<>` can manage your type properly.

### Using Your Own Allocators from Containers

To use your own allocator from a container, wrap it in `AZ::AZStdAlloc`, as the example below shows.

```
AZStd::vector<MyClass, AZ::AZStdAlloc<CustomAllocator>>
```

### Child Allocator Example

The code example below adds a custom allocator for the [Script Canvas gem](gems-system-gem-script-canvas.md).

**Example**

```
// Declaration of a child allocator for the ScriptCanvas module.
namespace ScriptCanvas
{
    class ScriptCanvasAllocator
        : public AZ::AllocatorBase<AZ::ChildAllocatorSchema<AZ::SystemAllocator>>
    {
    public:
        AZ_TYPE_INFO(ScriptCanvasAllocator, "{2C6478E2-3B0D-4DFF-88E2-ABCB3F10B96E}");
        using Schema = AZ::ChildAllocatorSchema<AZ::SystemAllocator>;
        using Base = AZ::AllocatorBase<Schema>;
        using Descriptor = Base::Descriptor;

ScriptCanvasAllocator()
            : Base("Script Canvas Allocator", "Child Allocator used to track Script Canvas allocations")
        {
            m_schema = new (&m_schemaStorage) Schema(Descriptor());
        }

pointer_type Allocate(size_type byteSize, size_type alignment, int flags, const char* name, const char* fileName, int lineNum, unsigned int suppressStackRecord) override
        {
            return Base::Allocate(byteSize, alignment, flags, name, fileName, lineNum, suppressStackRecord);
        }

pointer_type ReAllocate(pointer_type ptr, size_type newSize, size_type newAlignment) override
        {
            return Base::ReAllocate(ptr, newSize, newAlignment);
        }
    };

// Alias for using ScriptCanvasAllocator with std container types.
    using ScriptCanvasAZStdAlloc = AZ::AZStdAlloc<ScriptCanvasAllocator>;
} // namespace ScriptCanvas

// Specialize the AllocatorInstance for ScriptCanvas to provide the allocator stored within the ScriptCanvas gem.
// The allocator is stored with the ScriptCanvas module and therefore its lifetime lasts as long as the
// ScriptCanvas module is loaded.
namespace AZ
{
    template<>
    class AllocatorInstance<ScriptCanvas::ScriptCanvasAllocator>
    {
    public:
        using AllocatorType = ScriptCanvas::ScriptCanvasAllocator;
        using Descriptor = typename AllocatorType::Descriptor;
        friend class ScriptCanvas::ScriptCanvasModule;

static AllocatorType& Get()
        {
            if(!s_scriptCanvasAllocatorRef)
            {
                if (AZ::Environment::IsReady())
                {
                    s_scriptCanvasAllocatorRef = AZ::Environment::FindVariable<AllocatorType>(AZ::AzTypeInfo<AllocatorType>::Name());
                    AZ_Error("ScriptCanvas", s_scriptCanvasAllocatorRef, "ScriptCanvasModule has not been loaded yet");
                }
            }
            return *s_scriptCanvasAllocatorRef;
        }

static void Create(const Descriptor& desc = Descriptor())
        {
        }

static void Destroy()
        {
        }

static bool IsReady()
        {
            if(!s_scriptCanvasAllocatorRef)
            {
                s_scriptCanvasAllocatorRef = AZ::Environment::FindVariable<AllocatorType>(AZ::AzTypeInfo<AllocatorType>::Name());
            }
            return s_scriptCanvasAllocatorRef && s_scriptCanvasAllocatorRef->IsReady();
        }

private:
        static AZ::EnvironmentVariable<ScriptCanvas::ScriptCanvasAllocator> s_scriptCanvasAllocatorRef;
    };

AZ::EnvironmentVariable<ScriptCanvas::ScriptCanvasAllocator> AllocatorInstance<ScriptCanvas::ScriptCanvasAllocator>::s_scriptCanvasAllocatorRef;
```

In the next code example, ownership and creation of the child allocator belong to the `ScriptCanvas` module.

**Example**

```
// ScriptCanvas module creates and owns the child allocator.
namespace ScriptCanvas
{
    ////////////////////////////////////////////////////////////////////////////
    // ScriptCanvasModule
    ////////////////////////////////////////////////////////////////////////////

// Stores an environment variable within the ScriptCanvas Module
    static AZ::EnvironmentVariable<ScriptCanvasAllocator> s_scriptCanvasAllocator;

//! Create ComponentDescriptors and add them to the list.
    //! The descriptors will be registered at the appropriate time.
    //! The descriptors will be destroyed (and thus unregistered) at the appropriate time.
    ScriptCanvasModule::ScriptCanvasModule()
        : ScriptCanvasModuleCommon()
    {
        ScriptCanvasAllocator::Descriptor allocatorDescriptor;
        s_scriptCanvasAllocator = AZ::Environment::CreateVariable<ScriptCanvasAllocator>(AZ::AzTypeInfo<ScriptCanvasAllocator>::Name());
        s_scriptCanvasAllocator->Create(allocatorDescriptor);
    }

ScriptCanvasModule::~ScriptCanvasModule()
    {
        s_scriptCanvasAllocator->Destroy();
    }

AZ::ComponentTypeList ScriptCanvasModule::GetRequiredSystemComponents() const
    {
        return GetCommonSystemComponents();
    }
}
```

### Static Initialization

During a monolithic build, any allocation made at static initialization time (ahead of the allocators being bootstrapped) goes directly to the OS underneath. A fixed-size set keeps track of these static allocations, which return to the OS as they're freed. Memory tracking also lists them separately under the `Global` category. Set a breakpoint in `AZ::Internal::GlobalAlloc` to see what's being allocated globally.

### Legacy Memory Management

As of Lumberyard version 1.16, every `Cry*` allocation routine routes through `AZ::LegacyAllocator`, which you'll find in the `lumberyard_version\dev\Code\CryEngine\CryCommon\LegacyAllocator.h` file. `LegacyAllocator` shares the same lifetime as `OSAllocator` and draws its memory from `OSAllocator`.

Rather than tag their classes with allocators, `Cry` dynamic-link libraries replace the `new` and `delete` functions outright. The `USE_CRY_NEW_AND_DELETE` macro (`lumberyard_version\dev\Code\CryEngine\CryCommon\CryMemoryManager_impl.h`) governs that behavior. Keep this practice confined to `Cry` DLLs. In a monolithic build, `LegacyAllocator` intercepts every use of global `new` or `delete`, which means each allocation can be tracked and managed.

**Note**
From Lumberyard version 1.16 onward, overriding `operator new` and `operator delete` is something only Cry DLLs may do.

Each `Cry` static function that does memory allocation has now been dropped or else enclosed in `StaticInstance<T>`, which builds the functions lazily on their first use. You can rely on `StaticInstance<T>` from any DLL that both depends on `CryCommon` and pulls in the `lumberyard_version\dev\Code\CryEngine\CryCommon\platform_impl.h` file.

**Note**
Inside AZ code there's a `NewAndDelete.inl` file in the `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Memory\` directory. You can use this code within a gem DLL, but only in nonmonolithic mode. We don't recommend using it except to hunt down untagged classes or allocations.

## Code Example: Automatic Unreflection of Module Classes

### Code Example: Automatic Unreflection of Module Classes

Want a module's reflected classes pulled out of the `SerializeContext` on their own as the module unloads? Construct a class that owns its own memory allocator instance, kept apart from the `SerializeContext`.

Hold the reflected `GenericClassInfo` classes' allocations in the module right up to unload by placing the class in a static variable context. A static variable's destructor runs at module unload, so it gets the chance to unreflect each of the module's reflected `GenericClassInfo` classes at that point.

The whole thing is a safeguard against shutdown errors. Picture a gem that's already unloaded but still carries a reflected class: serializing that class through `SerializeContext` could trigger a shutdown error.

**Example DLL Cleanup Class**
In the code that follows, the `PerModuleGenericClassInfo` class keeps tabs, per `SerializeContext` registered with the module (`.dll` file), on that module's own reflections of `GenericClassInfo`.

```
/// DLL Cleanup Class
class SerializeContext::PerModuleGenericClassInfo final
{
public:
    PerModuleGenericClassInfo();
    ~PerModuleGenericClassInfo();

/// Creates GenericClassInfo and registers it with the current module if it
    /// has not already been registered.
    /// Returns a pointer to the class that was created by deriving from GenericClassInfo.
    template <typename T>
    typename SerializeGenericTypeInfo<T>::ClassInfoType* CreateGenericClassInfo();
private:

/// Creates a local OSAllocator which will be used by the data members to
    /// allocate memory from the operating system heap.
    AZ::OSAllocator m_moduleOSAllocator;

/// Creates a type alias to associative containers with a custom allocator interface.
    /// AZ::AZStdIAllocator wraps an IAllocator interface allocator and dynamically
    /// associates an allocator with a type.
    using GenericInfoModuleMap = AZStd::unordered_map<AZ::Uuid, AZ::GenericClassInfo*, AZStd::hash<AZ::Uuid>, AZStd::equal_to<AZ::Uuid>, AZ::AZStdIAllocator>;
    using SerializeContextSet = AZStd::unordered_set<SerializeContext*, AZStd::hash<SerializeContext*>, AZStd::equal_to<SerializeContext*>, AZ::AZStdIAllocator>;
    GenericInfoModuleMap m_moduleLocalGenericClassInfos;
    SerializeContextSet m_serializeContextSet;
};

/// Initializes the OSAllocator and constructs the associative containers with OSAllocator.
SerializeContext::PerModuleGenericClassInfo::PerModuleGenericClassInfo()
    : m_moduleLocalGenericClassInfos(AZ::AZStdIAllocator(&m_moduleOSAllocator))
    , m_serializeContextSet(AZ::AZStdIAllocator(&m_moduleOSAllocator))
{
}

/// Cleans up all GenericClassInfo objects created within the current .dll and
/// unregisters them from the SerializeContext.
SerializeContext::PerModuleGenericClassInfo::~PerModuleGenericClassInfo()
{
    // Cleans up the memory for the GenericClassInfo objects.
    for (const AZStd::pair<AZ::Uuid, AZ::GenericClassInfo*>& moduleGenericClassInfoPair : genericClassInfoContainer)
    {
        GenericClassInfo* genericClassInfo = moduleGenericClassInfoPair.second;
        // Explicitly invokes the destructor and clears the memory from the OSAllocator module.
        genericClassInfo->~GenericClassInfo();
        m_moduleOSAllocator.DeAllocate(genericClassInfo);
    }

// Reconstructs the associative containers with the OSAllocator so that the previously
    // allocated memory is cleared. This ensures that the associative containers do not
    // attempt to deallocate memory within their destructors.
    {
        m_moduleLocalGenericClassInfos = GenericInfoModuleMap(AZ::AZStdIAllocator(&m_moduleOSAllocator));
        m_serializeContextSet = SerializeContextSet(AZ::AZStdIAllocator(&m_moduleOSAllocator));
    }
}

/// Creates a GenericClassInfo object and registers it with the SerializeContext that is
/// managed by PerModuleGenericClassInfo class instance in the current .dll.
/// It will be unregistered with the SerializeContext when the current .dll unloads.
template<typename T>
typename SerializeGenericTypeInfo<T>::ClassInfoType* SerializeContext::PerModuleGenericClassInfo::CreateGenericClassInfo()
{
    using GenericClassInfoType = typename SerializeGenericTypeInfo<T>::ClassInfoType;

// Uses OSAllocator to allocate memory for the GenericClassInfoType and constructs it.
    // OSAllocator is then used to add the GenericClassInfoType to an associative container.

void* rawMemory = m_moduleOSAllocator.Allocate(sizeof(GenericClassInfoType), alignof(GenericClassInfoType));
    new (rawMemory) GenericClassInfoType();
    auto genericClassInfo = static_cast<GenericClassInfoType*>(rawMemory);
    if (genericClassInfo)
    {
        m_moduleLocalGenericClassInfos.emplace(genericClassInfo->GetSpecializedTypeId(), genericClassInfo);
    }
    return genericClassInfo;
}

// Static variable in a .cpp file.
// Constructs a static instance of the PerModuleGenericClassInfo class that manages
// GenericClassInfo objects for each loaded .dll or executable.
static SerializeContext::PerModuleGenericClassInfo s_ModuleCleanupInstance;
```
