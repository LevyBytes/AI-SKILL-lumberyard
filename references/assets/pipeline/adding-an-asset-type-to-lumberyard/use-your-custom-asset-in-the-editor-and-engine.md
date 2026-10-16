# Adding An Asset Type To Lumberyard: 4. Use Your Custom Asset in the Editor and Engine

<a id="source-4-use-your-custom-asset-in-the-editor-and-engine"></a>

From here on out, you're free to use your custom assets within your structures and components.

**To create components in the component editor**

1. Add fields of type `AZ::Data::Asset<T>` to your components, using the syntax that follows. In this example, `MyAsset` is the class you derived from `AssetData`.

```
   Az::Data::Asset<MyAsset> m_myAsset;
```

1. Reflect the fields you added by using editor reflection. For more information, see [Reflecting a Component for Serialization and Editing](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-system-reflect-component.md).

1. (Optional) Within your class's constructor, override the `m_myAsset` constructor to put the serializer's behavior in place. For more information, see `m_script` in the `lumberyard_version\dev\Code\Framework\AzFramework\AzFramework\Script\scriptcomponent.cpp` file.

Once these steps are behind you, your component shows up in the component editor with a field that takes an asset dragged and dropped from the **Asset Browser**. Drop the asset onto the socket and the component accepts it, at which point runtime or editor code can invoke functions such as `QueueLoad` on the asset.


Prerequisites: [owning Adding An Asset Type To Lumberyard (part 1) context](register-the-asset-with-the-asset-pipeline.md).
