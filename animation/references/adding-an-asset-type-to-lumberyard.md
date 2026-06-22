# Adding An Asset Type To Lumberyard (part 1)

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

### Adding an Asset Type to Lumberyard

Building a game can lead you to introduce a fresh kind of asset to Lumberyard. The newcomer might be a configuration file, a game-specific data asset, or structured data backed by an editor you wrote. This topic takes you through bringing a custom asset type into Lumberyard.

For an overview of the Lumberyard asset system, see [Programming the Lumberyard AZCore Runtime Asset System](asset-pipeline-asset-system-programming.md).

**Topics**
+ [Overview](#asset-pipeline-asset-type-adding-overview-of-steps)
+ [A. Registering Your Asset with the Asset Pipeline](#asset-pipeline-asset-type-adding-registering-your-asset-with-the-asset-pipeline)
+ [B. Enabling the Engine to Load and Stream the Asset](#asset-pipeline-asset-type-adding-enabling-the-engine-to-load-and-stream-the-asset)
+ [C. Customizing UI Interaction](#asset-pipeline-asset-type-adding-customizing-ui-interaction)

### Overview

Broadly, adding an asset type to Lumberyard comes down to three steps:

1. Getting the asset registered with the asset pipeline.

1. Letting the Lumberyard engine bring the asset in and stream it.

1. Optionally shaping how your asset behaves with the Lumberyard Editor UI and the **Asset Browser**.

Each step gets a fuller treatment after this overview. Not every step is mandatory, and they run from least to most integrated with the Lumberyard asset pipeline and editor.

### A. Register the Asset with the Asset Pipeline

You register your asset with the asset pipeline so it's set up for routine operations such as building, processing, copying, and deploying. That registration stamps the asset type with a fitting type ID and clears the way for the asset to enter the cache and the asset database. Which route you take to register it — a copy rule or written code — depends on your asset's file type.

#### Registering by Copying

Deploying your asset file by copying works when every one of these is true:
+ Your asset's processed or compiled form stays identical on every operating system and device.
+ No dependencies on other assets are declared by the asset.
+ When other source files change, the asset needn't be rebuilt.

#### Registering by Creating a Builder

Should your asset call for processing, compiling, or optimizing at run time, you've got a couple of options:
+ Create a [BuilderSDK builder](asset-builder-custom.md) to transform your source asset into its compiled form.
+ When your asset is pulled out of a scene file such as FBX and you want to plug into that file's pipeline, write a scene pipeline plug-in.

#### Copying Versus Creating a Builder

Shipping your source assets straight into your game can prove wasteful in cases like these:
+ Surplus tool data inside your asset has no reason to ship for every operating system or device.
+ Verifying or error-checking your files is something you want to do.
+ Optimizing your data is a goal.

In those situations, lean toward writing a [BuilderSDK builder](asset-builder-custom.md) rather than just copying your raw assets — even one that only compresses the assets or converts them into binary form.

### B. Enable the Engine to Load and Stream the Asset

Once the asset is registered with the asset pipeline, your next job is to let the Lumberyard engine load your asset type at run time and stream it in asynchronously.

Getting your asset ready for loading and streaming takes these steps:

1. **Create an asset data type** – Derive a class from `AZ::Data::AssetData` to stand for your loaded asset data. Register that class with `AZ_RTTI`; the class's UUID doubles as your asset's UUID in the Asset Processor database.

1. **Create an asset handler** – Build a singleton class deriving from `AZ::Data::AssetHandler` that loads, saves, and reads your data out of a buffer.

1. **Register your asset type handler with the asset system** – You do this by implementing a `RegisterHandler` function within your handler.

1. **Use your custom asset** – Within components, refer to your asset through `Asset<T>` members, which get reflected to the editor and for serialization.

### C. Customize UI Interaction

If you like, you can present your asset type to the UI (and other systems) and shape how it interacts with them, the **Asset Browser** included.

1. **Describe your asset type to the UI** – Lean on the `AssetTypeInfoBus` for integration with UI features such as the **Asset Browser**.

1. **Customize drag-and-drop behavior** – When you have components, reflecting onto them lets you add custom behavior. For instance, you can make your component the default one spawned when a game developer drags your asset into the viewport.

1. **Customize the context menu** – Context menu actions can be added so you can interact with your asset.

1. **Customize file open behavior** – Tailor file-open operations to produce custom behavior whenever someone interacts with your asset. You could, for example, have your asset type open inside a custom editor or spawn custom entities.

On top of that, the thumbnail API lets you produce thumbnails of your asset for the **Asset Browser** and other UI spots. It isn't covered here, but the related source code sits in the `lumberyard_version\dev\Code\Framework\AzToolsFramework\AzToolsFramework\Thumbnails` directory.

### A. Registering Your Asset with the Asset Pipeline

Registering your asset with the asset pipeline is how you make it known to the asset system and asset processor. Depending on your asset's file type, you register it either through a copy rule or by writing a [BuilderSDK builder](asset-builder-custom.md).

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

For more information, see [Configuring the Asset Pipeline](asset-pipeline-configuring.md).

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

For more information and examples, see the [Asset Builder API](asset-builder-custom.md).

#### Writing a Scene API Plug-in

Because the Scene API hands you the boilerplate, building a plug-in is just a matter of writing a handful of code hooks. For a sample Scene API plug-in, look at the `SceneLoggingExample` gem in the `lumberyard_version\dev\Gems` directory. That gem shows how logging can be wired into the asset pipeline: it adds a scene plug-in that emits logs for each node in the file. It makes a solid jumping-off point for your own code — swap the log output for whatever data-gathering or compiling functions you're after.

### Registration Versus Integration

After your asset is registered with the asset system, you can use the `AssetCatalogRequestBus` to locate it in the catalog by its ID or other attributes. What that lookup returns is the asset's path, size, and more, after which you can use [standard file handling](file-access-direct.md) to load it.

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
You can place asset handlers in gems. For information on adding code to gems, see [Using Gems to Add C++ Code to a Lumberyard Game](component-entity-system-pg-gems-code.md).

#### Using the Generic Asset Handler for Structured Data

When your asset is a serialized `AZ::Reflected` `ObjectStream`, you can turn to `GenericAssetHandler`, found in the `lumberyard_version\dev\Code\Framework\AzFramework\AzFramework\Asset\GenericAssetHandler.h` file. In its asset-loading callbacks, `GenericAssetHandler` invokes the usual `Serialize` and `Deserialize` functions and registers your types on your behalf.

Since assets such as classes, lists, vectors, and properties amount to structured data, they're a good fit for `GenericAssetHandler` to handle.

#### Writing a Handler for Custom Assets

Should you have a custom asset (such as bytes or custom formats), you'll need to write your own `AssetHandler`. To do that, implement `CreateAsset`, `LoadAssetData`, and the other functions in the code that follows:

```
// AZ::Data::AssetHandler
// CreateAsset is almost always implemented in the form:
// return aznew (your assetData class type)(id)
AZ::Data::AssetPtr CreateAsset(const AZ::Data::AssetId& id, const AZ::Data::AssetType& type) override;

// LoadAssetData is the main loading function. The stream that you are given is
// already attached to the file and ready to read into the 'asset' variable.
bool LoadAssetData(const AZ::Data::Asset<AZ::Data::AssetData>& asset, AZ::IO::GenericStream* stream, const AZ::Data::AssetFilterCB& assetLoadFilterCB) override;

// The following functions are for legacy compatibility. Most implementations of the functions
// simply wrap the file in a GenericStream and pass it to the LoadAssetData function above.
bool LoadAssetData(const AZ::Data::Asset<AZ::Data::AssetData>& asset, const char* assetPath, const AZ::Data::AssetFilterCB& assetLoadFilterCB) override;

// Destroy your asset in case you need to do cleanup. DestroyAsset usually just calls delete.
void DestroyAsset(AZ::Data::AssetPtr ptr) override;

// The AZ_RTTI type UUID(s) of your AssetData-derived classes.
void GetHandledAssetTypes(AZStd::vector<AZ::Data::AssetType>& assetTypes) override;

// CanHandleAsset usually returns true. Only useful if more than one handler is present for a single type.
bool CanHandleAsset(const AZ::Data::AssetId& id) const override;
```

With your handler built, go ahead and install the class you derived from `AssetHandler`.

**To install your asset handler with the asset system**

1. Inside your component, create an instance of the handler class.

1. On the asset manager instance, call `RegisterHandler`. For an example, see the `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Script\ScriptSystemComponent.*` files.
**Note**
Your component needn't be a system component, but some component has to exist to field the load-request calls.

#### Example Asset Handlers

For example asset handlers, see `MeshAssetHandler`, `ParticleAssetHandler`, and `ScriptAssetHandler` in the following locations:

`lumberyard_version\dev\Gems\LmbrCentral\Code\Source\Rendering\MeshAssetHandler.*`

`lumberyard_version\dev\Gems\LmbrCentral\Code\Source\Rendering\ParticleAssetHandler.*`

`lumberyard_version\dev\Gems\ScriptCanvas\Code\Editor\Include\ScriptCanvas\Assets\ScriptCanvasAssetHandler.h`

### 3. Register Your Asset Type and Handler with the Asset System

What this step does is register your handler to take charge of a specific asset type — namely the UUID of your asset data.

The registration code typically lands inside your handler in a `RegisterHandler` function, which you call during initialization, as the example below shows. The example registers an `<AssetType>` (that is, the UUID of the `AssetData` class type) with the asset catalog.

```
AZ::Data::AssetCatalogRequestBus::Broadcast(&AZ::Data::AssetCatalogRequests::EnableCatalogForAsset, AZ::AzTypeInfo<AssetType>::Uuid());

AZ::Data::AssetCatalogRequestBus::Broadcast(&AZ::Data::AssetCatalogRequests::AddExtension, m_extension.c_str()); // The extension of your type.

// Register your handler.
AZ_Assert(AZ::Data::AssetManager::IsReady(), "AssetManager isn't ready!");
AZ::Data::AssetManager::Instance().RegisterHandler(this, AZ::AzTypeInfo<AssetType>::Uuid());
```

Once you've described your asset type to the Lumberyard engine like this, your custom asset turns up in the **Asset Browser** ready to drag and drop. The asset shows its information and keeps itself current automatically.

### 4. Use Your Custom Asset in the Editor and Engine

From here on out, you're free to use your custom assets within your structures and components.

**To create components in the component editor**

1. Add fields of type `AZ::Data::Asset<T>` to your components, using the syntax that follows. In this example, `MyAsset` is the class you derived from `AssetData`.

```
   Az::Data::Asset<MyAsset> m_myAsset;
   ```

1. Reflect the fields you added by using editor reflection. For more information, see [Reflecting a Component for Serialization and Editing](component-entity-system-reflect-component.md).

1. (Optional) Within your class's constructor, override the `m_myAsset` constructor to put the serializer's behavior in place. For more information, see `m_script` in the `lumberyard_version\dev\Code\Framework\AzFramework\AzFramework\Script\scriptcomponent.cpp` file.

Once these steps are behind you, your component shows up in the component editor with a field that takes an asset dragged and dropped from the **Asset Browser**. Drop the asset onto the socket and the component accepts it, at which point runtime or editor code can invoke functions such as `QueueLoad` on the asset.

## C. Customizing UI Interaction

(Optional) You can present your asset type to the UI and then employ [EBus listeners](ebus-intro.md) to shape how your asset interacts with the **Asset Browser**.

### 1. Describing Your Asset Type to the UI

Beyond deriving your asset handler from `Az::Data::AssetHandler`, you can also derive it from `AZ::AssetTypeInfoBus::Handler` for user-interface purposes. `AssetTypeInfoBus` supplies Lumberyard with your asset type's friendly name, gets it to appear in the **Asset Browser**, gives it icons, and provides other UI-related features.

```
// AZ::AssetTypeInfoBus::Handler
// Return the AZ_RTTI typeid of your AssetData.
AZ::Data::AssetType GetAssetType() const override;

// Get a friendly display name for the Asset Browser and GUI.
const char* GetAssetTypeDisplayName() const override;

// Get a friendly group name ("textures", "Meshes"...) for Asset Browser filtering.
const char* GetGroup() const override;

// Get the name of the icon image file to use in the Asset Browser.
// For example, "Editor\Icons\Components\StaticMesh.png".
const char* GetBrowserIcon() const override;

// Specify the AZ_RTTI type of an editor component for GetComponentTypeId.
// After doing so, dragging this asset type to the viewport will:
// 1) Spawn an entity with the component
// 2) Assign the asset to the component for you.
AZ::Uuid GetComponentTypeId() const override;
void GetAssetTypeExtensions(AZStd::vector<AZStd::string>& extensions) override;
```

#### Use EBus Listeners to Implement Custom Behavior

To shape how your asset type works with the **Asset Browser** and viewport, use EBus listeners to override or extend behaviors such as these:

1. Default drag-and-drop behavior for viewport operations.

1. Default context menu (right-click) behavior for the **Asset Browser**.

1. Default file open behavior.

**Note**
Since a double-click amounts to a request to open a file, overriding file-open behavior overrides double-click behavior right along with it.

### 2. Customizing Drag-and-Drop Behavior

One way to alter the default drag-and-drop behavior is to edit the code already in the `AzAssetBrowserRequestHandler.cpp` file. A cleaner, more modular path is to register a higher-priority handler in your gem.

To customize the default drag-and-drop behavior, write code that listens on the `DragAndDropEventsBus`, as the example below shows.

```
AzQtComponents::DragAndDropEventsBus::Handler::BusConnect(AzQtComponents::DragAndDropContexts::EditorViewport);
```

From then on, your component picks up the `DragEnter`, `DragMove`, `DragLeave`, and `Drop` events shown in the code below.

```
DragEnter(QDragEnterEvent* event, AzQtComponents::DragAndDropContextBase& context)
DragMove(QDragMoveEvent* event, AzQtComponents::DragAndDropContextBase& context)
DragLeave(QDragLeaveEvent* event)
Drop(QDropEvent* event, AzQtComponents::DragAndDropContextBase& context)
```

The table below describes the events.

****

| Event | Description |
| --- | --- |
| DragEnter | Called when your item is dragged over the viewport. |
| DragMove | Called repeatedly after your item accepts the event. |
| DragLeave | Called when the item leaves the viewport, provided DragEnter accepted the event earlier. |
| Drop | Called if the game developer drops the item into the viewport. |

For more information, see `lumberyard_version\dev\Code\Framework\AzQtComponents\AzQtComponents\Buses\DragAndDrop.h` and `lumberyard_version\dev\Code\Sandbox\Editor\AzAssetBrowser\AzAssetBrowserRequestHandler.h`.

#### Priority of Handling

Handlers on the `DragAndDropEventsBus` are ordered by what their `GetPriority()` returns. Since the first handler to accept an event wins it, placing your component ahead of the others lets you override the default behavior.
