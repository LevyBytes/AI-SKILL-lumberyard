# Asset Memory Analyzer Gem: Instrumenting Code for Asset Memory Analysis

<a id="source-instrumenting-code-for-asset-memory-analysis"></a>

**Initial Loading of an Asset**
The **Asset Memory Analyzer** traps heap and VRAM allocations that occur over a slice of executing code, or scope, while an asset is flagged for recording. As a system begins loading a new asset, it should wrap the C++ scope where that asset may be allocating in the `AZ_ASSET_NAMED_SCOPE` macro. For instance:

```
#include <AzCore/Debug/AssetMemoryDriller.h>
 
Foo* LoadMyFooAsset(const char* name)
{
    AZ_ASSET_NAMED_SCOPE("Foo: %s", name);
    Foo* result = aznew Foo(name);  // The call to aznew will be recorded as associated with the asset "Foo: <name>"
     
    return result;  // Once we exit this function, the asset will no longer be in scope, and subsequent allocations will not be recorded
}
```

**Subsequent Processing of an Asset**
Later, when the asset is being updated, otherwise worked on, or handed across to a different thread, reach for the `AZ_ASSET_ATTACH_TO_SCOPE` macro together with a pointer the initial asset both allocated and tracked. From there, any further allocations stay tied to that same asset until the declaration's scope closes.

```
#include <AzCore/Debug/AssetMemoryDriller.h>
 
void UpdateAllFoos(const AZStd::vector<Foo*>& allFoos)
{
    for (Foo* foo : allFoos)
    {
        AZ_ASSET_ATTACH_TO_SCOPE(foo);  // Subsequent allocations in this scope will associate with any asset that was in scope when foo was allocated
        UpdateFoo(foo);
    }
}
 
void UpdateFoo(Foo* foo)
{
    aznew Bar;  // This automatically gets recorded with the owning asset for foo
    AZStd::thread doThreadedWork([foo]()
    {
        // Work being done on a different thread means we need to reattach to the owning asset
        AZ_ASSET_ATTACH_TO_SCOPE(foo);
        aznew Bar;  // This will now be recorded under the owning asset for foo
    });
    doThreadedWork.join();
}
```

You can attempt to attach to any pointer born while that asset held scope, *or even any slice of memory that was allocated to it*.

As an example, the code below is valid:

```
#include <AzCore/Debug/AssetMemoryDriller.h>
 
struct Baz
{
    int a;
    char* b;
    double c;
};
 
Baz* CreateBaz(const char* name)
{
    AZ_ASSET_NAMED_SCOPE(name);
    Baz* baz = aznew Baz;  // bar is associated with the named asset
    return baz;
}
 
void TestScopes()
{
    Baz* baz = CreateBaz("My test baz");
     
    {
        AZ_ASSET_ATTACH_TO_SCOPE(&baz->c);  // This works, even though "c" didn't have its own allocation
        baz->b = aznew char[32];  // This allocation will be recorded under the asset "My test baz"
    }
}
```

Attaching to an object allocated within a scope doesn't require holding its original pointer. That opens the door to attaching, across systems, to objects defined with multiple inheritance.


Prerequisites: [owning Asset Memory Analyzer Gem context](enable-the-asset-memory-analyzer.md), [coupled procedure, setup or caveats 304–346](ebus-allocation-tracking-policy-and-build-performance-caveats.md).
