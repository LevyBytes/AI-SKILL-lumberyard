# Programming the Lumberyard AZCore Runtime Asset System: AZ::Data::AssetHandler Derived Classes, Asset System Workflow, Conclusion

<a id="source-azdataassethandler-derived-classes"></a> <a id="source-asset-system-workflow"></a> <a id="source-conclusion"></a>

Each time you [create a new type of asset](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-asset-type-adding.md), you also build an `AssetHandler` for the new asset type. The handler's role is to create, load, save, and destroy assets at the asset manager's request. Once your asset handler has made an empty instance of your asset type, it reads serialized data into the in-memory form of `AssetData`.

To make a handler for a particular asset type, derive from the `AssetHandler` class and register one of your handler's instances with the asset manager. Since asset-handling functions may get called from several threads, the handlers have to be thread-safe. While an asset loads, the handler is free to block the calling thread.

### Asset System Workflow

Lumberyard pulls in assets two ways:
+ **Implicit** – When classes and structs contain `Asset<T>` members. As a structure deserializes, the serialization system checks whether it holds a member of type `Asset<T>`. When it does, the serialization system calls `GetAsset()` to fetch the asset from `AssetManager`.
+ **Explicit** – When `AssetManager`::`GetAsset()` or `Asset<T>::QueueLoad` is called explicitly.

The steps below lay out how the asset system operates.

1. `GetAsset(assetId)` calls `AssetManager` implicitly (through the serialization system) or explicitly.

1. `AssetManager` calls `GetAssetInfoById` to retrieve the information about the asset file.

1. If the asset is already loaded in the `m_assets` asset map, `AssetManager` returns a new `Asset<T>` instance of the existing asset and increments the reference count.

1. If the asset is not already loaded, `AssetManager` uses the information returned by `GetAssetInfoById` to look up the `AssetHandler` for the asset type.

1. `AssetManager` calls the asset handler's `CreateAsset` function to create a new empty instance for the data.

1. `AssetManager` inserts the asset into the empty instance.

1. `AssetManager` creates a loading job in a job worker thread pool. To load the asset data, the thread pool calls the `loadAssetdata` function on the handler in the worker pool.

1. If the `AssetManager` was told to block while the asset loads, it stops processing until the asset is loaded.

1. `AssetManager` returns the `Asset<T>` member.

### Conclusion

While `AssetCatalog`, `AssetHandler`, and `AssetData` all belong to the asset system, whoever consumes an asset deals with nothing beyond `Asset<T>` and `AssetManager`.


Prerequisites: [owning Programming the Lumberyard AZCore Runtime Asset System context](asset-system-classes.md).
