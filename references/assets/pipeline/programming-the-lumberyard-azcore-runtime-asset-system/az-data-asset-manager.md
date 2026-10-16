# Programming the Lumberyard AZCore Runtime Asset System

<a id="source-azdataassetmanager"></a> <a id="source-example-loading-an-asset-using-asset-manager"></a> <a id="source-more-about-automatic-reloading"></a> <a id="source-azframeworkassetcatalog"></a>

For retrieving assets, `AZ::Data::AssetManager` is the central hub. When you've set a component's `Asset<T>` fields to load their assets automatically, talking to the asset manager directly isn't necessary. The `AssetManager` class handles the following:
+ Keeps a hash table tying each asset ID to whichever `Asset<T>` instances are loaded at the moment.
+ Calls `FindAsset` to check whether an asset has loaded yet; when it hasn't, `FindAsset` returns a null reference.
+ Reloads assets on its own as they change on disk.
+ Keeps listeners posted about asset lifecycle changes. Events like an asset loading or unloading get signalled on the `AssetBus`, and the callback-based adapter for that bus goes by `AssetBusCallbacks`. For more information, see the `AssetCommon.h` file.

To grab an asset, call `GetAsset`. When the reference count is above zero, `GetAsset` returns an `Asset<T>` that's already loaded. If none is loaded yet, `GetAsset` starts loading a new `Asset<T>` instance.

#### Example: Loading an Asset Using Asset Manager

The code below uses `AssetManager` to load a script asset.

```
m_scriptAsset = AZ::Data::AssetManager::Instance().GetAsset<AZ::ScriptAsset>(assetIdToLoad); 
AZ::Data::AssetBus::Handler::BusConnect(m_scriptAsset.GetId());
```

Here, `m_scriptAsset` is a field of type `Asset<ScriptAsset>`.

For related code, see `lumberyard_version\dev\Code\Framework\AzToolsFramework\AzToolsFramework\ToolsComponents\ScriptEditorComponent.cpp`.

Bear these points in mind:
+ `GetAsset` brings the asset in asynchronously. By stashing the asset in the `m_scriptAsset` member, you make sure the reference count sits at `1` or higher.
+ Connecting to the `AssetBus` is how the code arranges to be told when the script asset finishes loading or otherwise becomes ready.
+ When the asset has already loaded, the `AssetBus` delivers the `OnAssetReady` event the instant you connect to the bus. Since connecting triggers a callback about the asset's state, there's no state-checking code for you to write.

#### More About Automatic Reloading

After an asset has loaded — and therefore carries a reference count above zero — it can still change on disk. When that happens, the asset manager constructs an instance of the refreshed asset and brings it in behind the scenes. By the time the updated asset finishes loading, two `Asset<T>`'s briefly coexist: one pointing at the old `AssetData` instance in memory, the other at the new. They share an `AssetId`. From here on, though, asking for the asset by `AssetId` returns the new instance and bumps its reference count. The asset manager also dispatches the `OnAssetReloaded(Asset<T>)` event to the `AssetBus`. That tells other systems to reload the asset by swapping their current `Asset<T>` member for the new instance, and it also keeps the reference count off zero for the span of the callback.

Below is a component holding an `Asset<T>` member variable that copes with live reloading. To begin, the component connects to the bus so it can watch for asset-reload events.

```
// Connect to the asset bus at the address of my currently assigned asset. 
// This notifies me when the script reloads.
Data::AssetBus::Handler::BusConnect(m_script.GetId());
```

When the `AssetManager` reports that a new script has reloaded, the `OnAssetReloaded` method's code clears out the old pointers. It then assigns the asset, which adjusts the reference counts for both the new and old versions.

```
void ScriptComponent::OnAssetReloaded(AZ::Data::Asset<AZ::Data::AssetData> asset)
{
    // Clean up any pointers to the old AssetData.
    UnloadScript(); 
    m_script = asset;  // This assignment increments the reference count of the new asset. 
                         // The old asset reference count decrements. 
    // Re-establish state into the new AssetData.
    LoadScript();
}
```

Because `m_script` is of type `Asset<ScriptAsset>`, it can simply lean on `Asset<T>`'s operator= to drop the old `Asset<T>`'s reference count and slot the new `Asset<T>` in its place.

Handling automatic reloading this way leaves each component free to decide how to react when its assets change. A component might, for example, take one of these routes:

1. Save the new `Asset<T>` on a queue and for later processing.

1. Discard the new `Asset<T>` and keep the old data.

1. Swap the references to the old and new versions immediately, as the script component does.

Bear these points in mind:
+ Since `Asset<T>` instances carry reference counts, the `AssetData` object wrapped inside them survives until the last class referencing it lets go.
+ Should `OnAssetReloaded` fire and the code fail to store the new `Asset<T>`, the reference count drops to zero and the asset unloads. Existing `Asset<T>` instances aimed at the old data stay valid right up until they're dropped.
+ Since messages such as `OnAssetReloaded` always arrive on the main thread, no mutexes are needed.

### AzFramework::AssetCatalog

A collection of lookup tables, the asset catalog tells the Lumberyard asset system whenever assets on the file system change. The asset manager watches the `AssetCatalogEventBus`. The moment that bus delivers the `OnCatalogAssetChanged` event, the asset manager begins upgrading assets — and that's how live reloading works.

To be told about assets that change on disk, connect to the `AssetCatalogEventBus`. From there, use the `AssetCatalogRequestBus` to ask the `AssetCatalog` to resolve assets by ID. For details, see the `AssetManagerBus.h` file.

The `AssetCatalogRequestBus` also carries functions for looking up asset dependencies, enumerating assets, and other low-level chores. Most of the time you won't need to call these directly.

**Note**
There's no need to touch the asset catalog directly unless you're writing low-level code that does custom file processing. Lean on the higher-level systems like `Asset<T>`, `AssetData`, and `AssetManager`, and those classes talk to the catalog for you.

For a manual lookup of asset file information, hand an `AssetId` to the `AssetCatalog`. `AssetCatalog` returns a struct holding the file's type, size, canonical name, and location.


Prerequisites: [owning Programming the Lumberyard AZCore Runtime Asset System context](asset-system-classes.md).
