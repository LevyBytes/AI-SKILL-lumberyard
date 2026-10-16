# Asset Memory Analyzer Gem: EBus allocation tracking policy and build/performance caveats



**EBus Processing of and Asset**
For every handler that receives an event, EBus handlers can automatically try to attach to a scope. This holds when the handler itself was allocated as part of an asset.

When the handler came into being while an asset was in scope, you can tweak an EBus like so:

```
#include <AzCore/Debug/AssetMemoryDriller.h>
 
class MyEvents : public AZ::EBusTraits
{
    // Process individual events by first attempting to attach to the asset that owns the handler
    template<typename Bus>
    using EventProcessingPolicy = Debug::AssetTrackingEventProcessingPolicy<Bus>;
 
    // Regular Ebus definitions
    virtual void MyFunction() = 0;
};
```

A handful of Lumberyard EBuses already rely on this, the **TickBus** among them. Spot others that ought to, and please add them! Don't reach for this `EventProcessingPolicy` by default where it doesn't fit.

Keep in mind that instrumentation carries some overhead, and that overhead can drag your project's performance down.

Standing up a fresh named scope calls for:
+ function calls
+ an environment lookup
+ locking a mutex
+ two hashtable lookups
+ thread-local modificationss

Attaching to a scope that already exists calls for:
+ function calls
+ an environment lookup
+ locking a mutex
+ a lookup in a large red-black tree
+ thread-local modificationss

Most often the cost is fairly small, yet it's large enough that you shouldn't scatter the `AZ_ASSET_ATTACH_TO_SCOPE` macro about or slap the `AssetTrackingEventProcessingPolicy` onto your EBus without cause — above all when there's little chance of attaching to anything.

With asset tracking switched off — that is, while the `AZ_ANALYZE_ASSET_MEMORY` macro stays undefined — instrumenting scopes costs nothing whatsoever. That's the default in **performance** builds.

**Note**
In **debug** builds alone, EBuses using the `AssetTrackingEventProcessingPolicy` still pay a function-call indirection per handler attached to the bus. Outside debug builds, that call gets inlined away.

Prerequisites: [owning Asset Memory Analyzer Gem context](enable-the-asset-memory-analyzer.md), [coupled procedure, setup or caveats 225–303](instrumenting-code-for-asset-memory-analysis.md).
