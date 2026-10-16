# Memory Management

<a id="source-memory-management"></a> <a id="source-memory-management-1"></a> <a id="source-memory-allocations"></a> <a id="source-memory-issues-caused-by-static-variables"></a> <a id="source-static-local-variable-example"></a> <a id="source-global-static-variable-example"></a>

For memory work in Lumberyard, rely on the AZ memory management calls, and steer clear of static variables whose constructors either allocate memory or attach to EBuses.

### Memory Allocations

Follow these recommended practices whenever you allocate memory:
+ Avoid calling `new`, `malloc`, and comparable allocators on their own. Route allocations through the AZ memory manager instead, via `aznew`, `azmalloc`, `azfree`, `azcreate`, and `azdestroy`.
+ Specify the allocator in each class.
+ Use child allocators. So that resource usage stays tagged and traceable, a new gem or subsystem should declare its own allocator or build a `ChildAllocator` that points back to an existing one. For a worked example of building a child allocator, see [Creating an Allocator](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/memory-allocators.md#memory-allocators-creating-an-allocator).

**Reason**: Rather than a raw system allocator like the managed memory found in C# or Java, Lumberyard's core AZ systems deliver a memory-managed environment. Within Lumberyard, those core AZ systems supply speed, safety, and the tooling needed to track how memory is used.

To read up on Lumberyard's allocator scheme and how new allocators work, see [Manually Allocating Memory](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/memory-allocators.md#memory-allocators-manually-allocating-memory).

### Memory Issues Caused by Static Variables

When you write the constructors and destructors of static variables, steer clear of all of the following:
+ Allocating memory with the AZ memory allocator system.
+ Deallocating memory with the AZ memory allocator system.
+ Connecting to EBuses
+ Disconnecting from EBuses.

The same restrictions hold for global static variables, function-local static variables, and containers alike.

**Reason:** The memory of Lumberyard's classes and container types is handled through the AZ memory allocator system. The catch is that class static variables and containers may try to reach that system either before it has been created or after it has already been torn down. Bear these points in mind:
+ During application startup, or as a gem loads, a crash is possible if a static variable reaches for the AZ system allocator before that allocator has come into existence.
+ During shutdown, a crash is possible if a static variable tries to free memory back to the AZ system heap once the AZ system allocator is gone.

Keep in mind that a static variable lives until the module that declares it is unloaded. Inside statically linked libraries, that means a static variable persists for the whole run of the application.

### Static Local Variable Example

The sample code below, drawn from the Lumberyard version 1.17 AzFramework (`\dev\Code\Framework\AzFramework\AzFramework\Physics\DefaultDebugDrawSettings.h`), relies on function-static container variables whose destructors depend on `AZ::SystemAllocator`.

**Example**

namespace Physics
{
    AZ_INLINE void GetDefaultDebugDrawSettings(DebugDrawSettings& settings)
    {
        static AZStd::vector&lt;Vec3&gt; cryVerts;      // These function static container variables use AZ::SystemAllocator.
        static AZStd::vector&lt;ColorB&gt; cryColors;
        //...
    }
}

Out of the box, the `AZStd::vector` class draws on the `SystemAllocator`. Calling this function during application shutdown, at a point where `SystemAllocator` is already gone, triggers a deletion against a heap that no longer exists.

### Global Static Variable Example

During startup, the code below tries to build a global static variable whose constructor attaches to an EBus:

**Example**

// Example of a global static variable that connects to an EBus.
namespace LmbrCentral
{
    // Wraps an IMaterial pointer so that BehaviorContext can use it.
    class MaterialHandle
        : public AZ::RenderNotificationsBus::Handler
    {
    public:
        AZ_CLASS_ALLOCATOR(MaterialHandle, AZ::SystemAllocator, 0);
        AZ_TYPE_INFO(MaterialHandle, "{BF659DC6-ACDD-4062-A52E-4EC053286F4F}");
        MaterialHandle()
        {
            AZ::RenderNotificationsBus::Handler::BusConnect();
        }
//...
// Later in the code, a MaterialHandle in global space is declared:
MaterialHandle g_defaultMaterialHandle;

This code brings the engine down the moment the module holding the global definition is loaded. The global's constructor reaches for the EBus, but the EBus system isn't ready yet, because it depends on an environment variable owned by a module that hasn't been initialized at that point.
