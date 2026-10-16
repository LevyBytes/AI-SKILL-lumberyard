# Adding An Asset Type To Lumberyard

<a id="source-using-the-generic-asset-handler-for-structured-data"></a> <a id="source-writing-a-handler-for-custom-assets"></a> <a id="source-example-asset-handlers"></a> <a id="source-3-register-your-asset-type-and-handler-with-the-asset-system"></a>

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


Prerequisites: [owning Adding An Asset Type To Lumberyard (part 1) context](register-the-asset-with-the-asset-pipeline.md).
