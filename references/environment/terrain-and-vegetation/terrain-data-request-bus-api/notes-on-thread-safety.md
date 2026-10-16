# TerrainDataRequestBus API: Notes on thread safety

<a id="source-notes-on-thread-safety"></a>

Multi-threaded use was a design goal for `TerrainDataRequestBus`. To get good thread-safe performance out of the API, keep the following guidance in mind.

**For loops running outside of the Main thread**

**Unsafe and Fast (Bad)**
Switching levels or stepping in and out of Game Mode triggers creation and destruction of the **Legacy Terrain** level component on the Main thread, as shown in the snippet below.

```
        
auto terrain = AzFramework::Terrain::TerrainDataRequestBus::FindFirstHandler();
for ()
{
    float height = terrain->GetHeightFromFloats(x,y);
    //Do something.
}
```

**Safe and Slow (Better)**
Each call against a thread-safe EBus in the following snippet acquires and releases its internal mutex on every invocation.

```
            
for ()
{
    float height = 0.0f;
    AzFramework::Terrain::TerrainDataRequestBus::Broadcast(height,
        &AzFramework::Terrain::TerrainDataRequest::GetHeightFromFloats,x,y,
        AzFramework::Terrain::TerrainDataRequest::Sampler::BILINEAR);
    //Do something.
}
```

**Safe and Fast (Best)**
Here, `EnumerateHandlers` takes the EBus mutex a single time so your code can run, then releases that mutex once the work has finished.

```
            
auto enumerationCallback = [&](AzFramework::Terrain::TerrainDataRequests* terrain) -> bool
{
    float height = terrain->GetHeightFromFloats(x,y);
    //Do something.
 
    // Only one handler should exist.
    return false;
};
AzFramework::Terrain::TerrainDataRequestBus::EnumerateHandlers(enumerationCallback);
```

**A lock-less alternative**
If you decide when threads or jobs begin and end, a lock-free approach is to derive from `TerrainDataNotificationBus` and halt or resume your threads/jobs in response to one of these callbacks:
**`AzFramework::Terrain::TerrainDataNotificationBus`**

```
            
virtual void OnTerrainDataCreateBegin() {};
virtual void OnTerrainDataCreateEnd() {};
 
virtual void OnTerrainDataDestroyBegin() {};
virtual void OnTerrainDataDestroyEnd() {};
```

**Fast and safe, assuming proper usage of `TerrainDataNotificationBus`**
Provided no thread or job is ever active while the legacy terrain system is built or torn down, the case below is both safe and fast:

```
        
auto terrain = AzFramework::Terrain::TerrainDataRequestBus::FindFirstHandler();
for ()
{
    float height = terrain->GetHeightFromFloats(x,y);
    //Do something.
}
```


Prerequisites: [owning section or bus context](overview.md).
