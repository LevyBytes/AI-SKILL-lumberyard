# Adding An Asset Type To Lumberyard

<a id="source-adding-an-asset-type-to-lumberyard-part-1"></a> <a id="source-adding-an-asset-type-to-lumberyard"></a> <a id="source-overview"></a> <a id="source-a-register-the-asset-with-the-asset-pipeline"></a> <a id="source-registering-by-copying"></a> <a id="source-registering-by-creating-a-builder"></a> <a id="source-copying-versus-creating-a-builder"></a> <a id="source-b-enable-the-engine-to-load-and-stream-the-asset"></a> <a id="source-c-customize-ui-interaction"></a>

Building a game can lead you to introduce a fresh kind of asset to Lumberyard. The newcomer might be a configuration file, a game-specific data asset, or structured data backed by an editor you wrote. This topic takes you through bringing a custom asset type into Lumberyard.

For an overview of the Lumberyard asset system, see [Programming the Lumberyard AZCore Runtime Asset System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-asset-system-programming.md).

**Topics**
+ [Overview](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-pipeline-asset-type-adding.md#asset-pipeline-asset-type-adding-overview-of-steps)
+ [A. Registering Your Asset with the Asset Pipeline](registering-your-asset-with-the-asset-pipeline.md)
+ [B. Enabling the Engine to Load and Stream the Asset](registering-your-asset-with-the-asset-pipeline.md)
+ [C. Customizing UI Interaction](../customizing-ui-interaction.md)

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
+ Create a [BuilderSDK builder](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md) to transform your source asset into its compiled form.
+ When your asset is pulled out of a scene file such as FBX and you want to plug into that file's pipeline, write a scene pipeline plug-in.

#### Copying Versus Creating a Builder

Shipping your source assets straight into your game can prove wasteful in cases like these:
+ Surplus tool data inside your asset has no reason to ship for every operating system or device.
+ Verifying or error-checking your files is something you want to do.
+ Optimizing your data is a goal.

In those situations, lean toward writing a [BuilderSDK builder](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/asset-builder-custom.md) rather than just copying your raw assets — even one that only compresses the assets or converts them into binary form.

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
