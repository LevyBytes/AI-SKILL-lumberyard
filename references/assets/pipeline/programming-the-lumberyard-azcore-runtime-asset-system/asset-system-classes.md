# Programming the Lumberyard AZCore Runtime Asset System

<a id="source-programming-the-lumberyard-azcore-runtime-asset-system-configuring-image-processing-generating-mip-maps"></a> <a id="source-overview"></a> <a id="source-programming-the-lumberyard-azcore-runtime-asset-system"></a> <a id="source-programming-the-lumberyard-azcore-runtime-asset-system-1"></a> <a id="source-asset-system-classes"></a> <a id="source-azdataassetdata-derived-classes"></a> <a id="source-azdataasset-templated-class"></a> <a id="source-integration-with-ui-property-grids"></a>

To stream assets in asynchronously and activate them, both the Lumberyard Editor and the Lumberyard runtime code lean on the AZCore runtime asset system. This topic lays out how the asset system's classes work together and shows how to load already-built assets into a live instance of the engine.

**Note**
For information on compiling and building assets, see [Working with the Asset Pipeline and asset files](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-intro.md).

### Asset System Classes

These classes and class families make up the Lumberyard asset system:
+ [AZ::Data::AssetData Derived Classes](asset-system-classes.md)
+ [AZ::Data::AssetManager](az-data-asset-manager.md)
+ [AzFramework::AssetCatalog](az-data-asset-manager.md)
+ [AZ::Data::AssetHandler Derived Classes](az-data-asset-handler-derived-classes.md)

Each class gets a closer look in the sections that follow. The source code sits in the `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Asset` directory.

### AZ::Data::AssetData Derived Classes

An `AssetData` class stands for the in-memory data of a loaded asset. You describe a given kind of asset by deriving from the `AssetData` base class, which furnishes the asset with an `AssetID` and a reference-count member variable.

These Lumberyard classes derive from `AssetData`:

****

| AssetData Class | Source Code Location |
| --- | --- |
| ScriptAsset | lumberyard_version\dev\Code\FrameworkNoteBeg\AzCore\AzCore\Script\ScriptAsset.h |
| SliceAsset | lumberyard_version\dev\Code\Framework\AzCore\AzCore\Slice\SliceAsset.h |
| MeshAsset | lumberyard_version\dev\Gems\LmbrCentral\Code\include\LmbrCentral\Rendering\MeshAsset.h |
| ParticleAsset | lumberyard_version\dev\Gems\LmbrCentral\Code\include\LmbrCentral\Rendering\ParticleAsset.h |

**Note**
Bringing your own asset type into Lumberyard breaks down into these broad steps:
Derive your type from `AssetData`.
Declare an `AZ_RTTI` type for the asset to ensure that it has a UUID.
Add the member fields or structs that store your data in memory at run time.
For more information, see [Adding an Asset Type to Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-asset-type-adding.md).

### AZ::Data::Asset&lt;T&gt; Templated Class

As a rule, components that draw on assets directly or indirectly hold no pointer to your `AssetData`-derived class; instead they carry a member of type `Asset<T>`. Behaving much like a smart pointer, the `AZ::Data::Asset<T>` templated class wraps an `AssetData`-derived class, which is what `T` resolves to.

Reaching for `Asset<T>` gets you the following:
+ Automatic dependency tracking for components that are part of slices.
+ Automatic reference counting.
+ Automatic reloading of asset data when the asset changes on disk.
+ Explicit lifecycle management functions like `IsLoaded()` and `QueueLoad()`.
+ Reference count tracking to ensure correct behavior for copy operators.
+ Control over how the `Asset<T>` class loads its data. You spell out the loading behavior by handing flags to the `Asset<T>` member variable's constructor.

Here are the options on offer:
+ The class starts loading its data on its own, then holds off activating the component the data is meant for until that data is ready.
+ The class puts your asset data's load on a queue.
+ The class waits for you to trigger the load yourself.

**Note**
A loaded asset stays loaded for as long as a live `Asset<T>` points at it. Reference counting of the asset isn't something the asset manager does. The asset comes unloaded once the last system holding an `Asset<T>` reference drops it and the asset's reference count hits `0`.

#### Integration with UI Property Grids

Your component's `Asset<T>` member fields can show up in UI property grids, such as those in the Entity Inspector. For a component's field to surface in Lumberyard Editor, declare the `Asset<T>` field as a member variable and reflect that into the editor. With that done, game developers can drag an asset out of the **Asset Browser** onto the property field to bind it to the component.

Bear these points in mind:
+ Reflect the `Asset<T>` member variable the same way you'd reflect any other member variable of your component.
+ Lumberyard manages asset IDs for you automatically. There's no need to handle them yourself.
+ Along with the `AssetId`, `Asset<T>` fields serialize extra information such as that `AssetId`'s last known name.
+ Once an `AssetId` is bound to a component, the `AssetId` is saved whenever the component is saved. On the component's next load, the asset loads automatically provided you set the right flag in the `Asset<T>` constructor.
