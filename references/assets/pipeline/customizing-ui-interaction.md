# C. Customizing UI Interaction

<a id="source-c-customizing-ui-interaction"></a> <a id="source-1-describing-your-asset-type-to-the-ui"></a> <a id="source-use-ebus-listeners-to-implement-custom-behavior"></a> <a id="source-2-customizing-drag-and-drop-behavior"></a> <a id="source-priority-of-handling"></a>

(Optional) You can present your asset type to the UI and then employ [EBus listeners](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md) to shape how your asset interacts with the **Asset Browser**.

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
