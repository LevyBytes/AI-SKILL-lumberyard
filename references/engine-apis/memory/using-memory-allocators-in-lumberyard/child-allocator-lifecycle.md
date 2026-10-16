# Using Memory Allocators in Lumberyard

<a id="source-static-initialization"></a> <a id="source-legacy-memory-management"></a>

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


Prerequisites: [owning command, object or section context](manually-allocating-memory.md), [full section setup and conditions](creating-an-allocator.md).
