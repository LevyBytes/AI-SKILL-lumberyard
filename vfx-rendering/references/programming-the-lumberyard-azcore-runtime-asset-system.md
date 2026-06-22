# Programming The Lumberyard Azcore Runtime Asset System, Configuring Image Processing, Generating Mip Maps

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Programming the Lumberyard AZCore Runtime Asset System; Configuring Image Processing; Generating Mip Maps.

## Programming the Lumberyard AZCore Runtime Asset System

### Programming the Lumberyard AZCore Runtime Asset System

To stream assets in asynchronously and activate them, both the Lumberyard Editor and the Lumberyard runtime code lean on the AZCore runtime asset system. This topic lays out how the asset system's classes work together and shows how to load already-built assets into a live instance of the engine.

**Note**
For information on compiling and building assets, see [Working with the Asset Pipeline and asset files](asset-pipeline-intro.md).

### Asset System Classes

These classes and class families make up the Lumberyard asset system:
+ [AZ::Data::AssetData Derived Classes](#asset-pipeline-asset-system-programming-azdataassetdata-derived-classes)
+ [AZ::Data::AssetManager](#asset-pipeline-asset-system-programming-azdataassetmanager)
+ [AzFramework::AssetCatalog](#asset-pipeline-asset-system-programming-azframeworkassetcatalog)
+ [AZ::Data::AssetHandler Derived Classes](#asset-pipeline-asset-system-programming-azdataassethandler-derived-classes)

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
For more information, see [Adding an Asset Type to Lumberyard](asset-pipeline-asset-type-adding.md).

### AZ::Data::Asset<T> Templated Class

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

### AZ::Data::AssetManager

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

### AZ::Data::AssetHandler Derived Classes

Each time you [create a new type of asset](asset-pipeline-asset-type-adding.md), you also build an `AssetHandler` for the new asset type. The handler's role is to create, load, save, and destroy assets at the asset manager's request. Once your asset handler has made an empty instance of your asset type, it reads serialized data into the in-memory form of `AssetData`.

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

## Configuring Image Processing

### Configuring Image Processing

Asset Processor handles images and textures on its own, readying them for Lumberyard game creation. Drop an image file anywhere inside your Lumberyard directory and Asset Processor notices it and converts it into a game-ready asset. Lumberyard ships several configuration files that govern the conversion, covering things like which colorspace to apply, the texture size, [whether to generate mip maps](asset-pipeline-generating-mipmaps.md), and more.

By [editing the configuration files](asset-pipeline-creating-image-processing-presets.md#asset-pipeline-creating-presets-imagecompiler-rc), you can build presets of your own. To put them to use, tack an existing or custom suffix onto your image file names. Reading those suffixes, Asset Processor selects the right preset and converts each image automatically.

Once Asset Processor finishes converting an image, the resulting `.dds` asset lands in the matching `lumberyard_version\dev\Cache` directory. The original source image stays where it was, unchanged.

To convert the image files, Asset Processor calls the Resource Compiler, `rc.exe` (found in `lumberyard_version\dev\Bin64vc141\rc`). The Resource Compiler also bundles an [image tool](asset-pipeline-images-using-resourcecompiler-image-tool.md), which lets you hand-pick image presets, mip maps, and similar settings. That image tool can also emit an `imagefilename.exportsettings`, which you'll want to commit if your project uses source control such as Perforce. Committing the `.exportsettings` file keeps the texture rendering the same for everyone on the project.

Lumberyard supports these image file types:
+ TIFF – No grayscale
+ TGA – Indexed or true color only; no grayscale
+ PNG – RGB or RGBA only; no grayscale
+ BMP – Any format
+ GIF – Supported, but not an ideal texture format
+ JPG – Any format

The diagram below depicts the broad image-conversion workflow.

**Topics**
+ [Creating Image Processing Presets](asset-pipeline-creating-image-processing-presets.md)
+ [Using Image Naming Conventions](asset-pipeline-using-image-naming-conventions.md)
+ [Using the Resource Compiler Image Tool](asset-pipeline-images-using-resourcecompiler-image-tool.md)
+ [Generating Mip Maps](asset-pipeline-generating-mipmaps.md)

## Generating Mip Maps

### Generating Mip Maps

A [mip map] set is a chain of optimized images built from one image, each dropping in resolution from the last by a power of two. Mip maps cut the time and compute it takes to render an image in a game. The lower-resolution levels come into play when the viewing distance is far enough that the missing detail goes unnoticed, while the higher-resolution levels cover objects near the camera that have to look sharp.

Switch on mip maps in Lumberyard and Resource Compiler builds six of them for that image automatically. The largest matches your image's original dimensions, and each step down is smaller by a power of two.

**Example**
Start with a 1024x1024 image and you'll get mip maps at 1024x1024, 512x512, 256x256, 128x128, 64x64, and 32x32.

**Example**
Start with a 4096x4096 image and you'll get mip maps at 4096x4096, 2048x2048, 1024x1024, 512x512, 256x256, and 128x128.

**Note**
Most stock presets already enable mip maps. Roll your own preset and you'll need to turn them on yourself.

When mip maps are off, the **MIP Control** tab shows **none (0)** beneath **Mip maps**.

**To enable mip maps for an image processing preset**

1. Using a text editor, open the `rc.ini` file from the `lumberyard_version\dev\Bin64vc141\rc` directory.

For more information, see [Creating Image Processing Presets](asset-pipeline-creating-image-processing-presets.md).

1. Add `mipmaps=1` to the definition.
**Example**

```
   ...
   [AwesomeImage]
   pixelformat=BC1
   pixelformat:es3=ETC2
   pixelformat:ios=PVRTC2
   ;pixelformat:es3=ASTC_4x4
   ;pixelformat:ios=ASTC_6x6
   rgbweights=ciexyz
   powof2=1
   mipmaps=1
   colorspace=sRGB,auto
   ;discardalpha=1
   filemasks=*_awesome*
   ...
   ```

To turn mip maps off, set `mipmaps=0`.

### Adjusting Alpha Test on Mip Maps

The Alpha Test value can be tuned per mip map from the **MIP Control** tab of the Resource Compiler image tool.

**To adjust Alpha Test for each mip map**

1. Per mip map, drag the sliders or type a number into the box.

1. Select **Maintain alphatest coverage** to preserve an object's shape and opacity at a distance, which matters for things like leaves on a tree. Leave this option off and, at the coarser mip levels, those leaves can lose their outline.
