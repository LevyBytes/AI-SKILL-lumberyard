# Adding An Asset Type To Lumberyard

<a id="source-a-registering-your-asset-with-the-asset-pipeline"></a> <a id="source-copying-assets"></a> <a id="source-custom-built-assets"></a> <a id="source-writing-a-buildersdk-builder"></a> <a id="source-writing-a-scene-api-plug-in"></a> <a id="source-registration-versus-integration"></a> <a id="source-b-enabling-the-engine-to-load-and-stream-the-asset"></a> <a id="source-1-create-an-assetdata-type"></a> <a id="source-asset-instances-and-asset-data"></a> <a id="source-2-create-an-asset-handler"></a>

Registering your asset with the asset pipeline is how you make it known to the asset system and asset processor. Depending on your asset's file type, you register it either through a copy rule or by writing a [BuilderSDK builder](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md).

### Copying Assets

For copying assets, the usual move is a copy rule placed in a configuration file. Which configuration file you reach for hinges on what you're trying to achieve.
+ To copy assets as-is into the cache, add a copy rule to your `lumberyard_version\dev\AssetProcessorPlatformConfig.ini` file.
+ When the asset type belongs to a particular gem, put it in that gem's root directory (the one holding the `gem.json` file) rather than in the `AssetProcessorGemConfig.ini`. This takes precedence over the platform configuration file but yields to the game configuration file.
+ When the asset type is tied to a specific game project, add it to that game directory's `AssetProcessorGamePlatformConfig.ini` file instead of to the `AssetProcessorPlatformConfig.ini` file.

A copied asset leans on a copy-rule entry along the lines of the example below. Each rule name has to be unique. In the example, the `dba` copy rule copies `*.dba` files and stamps their type with a UUID. The catalog then lists the asset under the type you assign it. That type ties the asset to the `AssetHandler` you create, which is what lets the handler load it.

```
[RC dba]
glob=*.dba
params=copy
productAssetType={511562BE-65A5-4538-A5F1-AC685366243E}
version=1
```

For more information, see [Configuring the Asset Pipeline](../configuring-the-asset-pipeline/platforms-section.md).

### Custom-Built Assets

For custom-built assets, you can go with either a BuilderSDK builder or a Scene API plug-in. Where the asset is pulled out of an `.fbx` file, a Scene API plug-in is the way to go. With either choice, you skip the `.ini`-file edits that copying assets demands.

#### Writing a BuilderSDK Builder

A BuilderSDK builder you write to make the asset should populate the product info `struct` for every asset it turns out. That product info `struct` carries these fields:

****

| Field | Description |
| --- | --- |
| Filename | The name of the asset file. |
| Asset type | The UUID of the class that you derived from Az::AssetData. |
| SubID | Any u32 integer that disambiguates different outputs from the same source. If your source files produce only one product, you can use 0. |
| Legacy SubIDs | SubIDs for backward compatibility. |

For more information and examples, see the [Asset Builder API](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md).

#### Writing a Scene API Plug-in

Because the Scene API hands you the boilerplate, building a plug-in is just a matter of writing a handful of code hooks. For a sample Scene API plug-in, look at the `SceneLoggingExample` gem in the `lumberyard_version\dev\Gems` directory. That gem shows how logging can be wired into the asset pipeline: it adds a scene plug-in that emits logs for each node in the file. It makes a solid jumping-off point for your own code — swap the log output for whatever data-gathering or compiling functions you're after.

### Registration Versus Integration

After your asset is registered with the asset system, you can use the `AssetCatalogRequestBus` to locate it in the catalog by its ID or other attributes. What that lookup returns is the asset's path, size, and more, after which you can use [standard file handling](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/file-access-direct.md) to load it.

Bare registration of an asset has its uses here and there, but going all the way to full integration with the Lumberyard asset system brings plenty of upside, such as:
+ Automatic live reloading
+ Automatic asynchronous streaming
+ Automatic drag-and-drop support in the **Asset Browser**
+ Thumbnails

### B. Enabling the Engine to Load and Stream the Asset

The sections that follow lay out what integration with Lumberyard's asset system requires.

### 1. Create an AssetData Type

To get an in-memory, usable representation of an image for your asset, derive a class from `AZ::Data::AssetData`. You don't load the asset from that `AssetData`-derived class; rather, the class is your asset's in-memory form, which the game processes against directly. Ask `AssetManager` for the asset and the asset manager applies a reference count, with that single asset class shared across every consumer of the asset. As you build an asset class, keep the following in view:
+ You can place `AssetData`-derived classes in gems.
+ Your asset class must carry an `AZ_RTTI` declaration, complete with a UUID for the class's type. The UUID you pick for this type is in fact the asset type it stands for, and it matches the type you feed into your asset builder or copy rule.
+ Although an `AssetData`-derived class usually holds asset data kept in memory for use at run time, that's not a hard requirement. For special situations (third-party constraints, say), your class can merely hand back a handle to a foreign system that owns the asset data.
+ For a sample class deriving from `Az::Data::AssetData`, see the `ScriptCanvasAsset` class in the Lumberyard code at `lumberyard_version\dev\Gems\ScriptCanvas\Code\Editor\Include\ScriptCanvas\Assets\ScriptCanvasAsset.h`.

#### Asset Instances and Asset Data

Grasping how asset `instances` differ from asset `data` matters here.

An `AssetData`-derived class holds the asset data shared across the instances that use it. Whatever data is unique to a single instance belongs in that instance. Take an animation asset: it generally carries the actual animation curves and samples, and just one copy of it loads no matter how many characters draw on the animation. Each character instance, though, owns an extra block of data tracking which frame the animation sits on for that instance.

`AssetData` objects aren't immutable — they frequently shift over time. A texture, for one, may bring in higher LOD (level-of-detail) objects, while procedural textures and meshes can evolve as time goes on. Even so, every instance using an asset shares one and the same pointer to it, so they all change together when the asset changes. That holds true even when an instance points to an asset held in a foreign system.

### 2. Create an Asset Handler

An asset handler is what you write to read assets from buffer and turn them into your `AssetData` type. As a rule, there's just one such handler per asset type. The asset handler class doubles as your asset factory for that type, since it can create and destroy your `AssetData`-derived class. The `AssetHandler` runs as a singleton whose functions get called on asynchronous job threads.

**Note**
You can place asset handlers in gems. For information on adding code to gems, see [Using Gems to Add C++ Code to a Lumberyard Game](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-pg-gems-code.md).


Prerequisites: [owning Adding An Asset Type To Lumberyard (part 1) context](register-the-asset-with-the-asset-pipeline.md).
