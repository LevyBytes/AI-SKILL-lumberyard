# Adding An Asset Type To Lumberyard (part 2)

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

As assets get dragged out of the **Asset Browser**, the drag event's `MimeData` function holds one or more `AssetBrowserEntry` pointers.

A few utility functions take some of the work out of writing your drag handlers. The example below comes from `lumberyard_version\dev\Code\Sandbox\Editor\AzAssetBrowser\AzAssetBrowserRequestHandler.cpp`:

```
AssetBrowserEntry::ForEachEntryInMimeData<ProductAssetBrowserEntry>(event->mimeData(),
        [&](const ProductAssetBrowserEntry* product)
        {
            SpawnEntityAtPoint(product, viewportDragContext, spawnedEntities, spawnTicket);
        });
```

Hand `ForEachEntryInMimeData<T>` one of the `AssetBrowser` entry types (`SourceAssetBrowserEntry`, `ProductAssetBrowserEntry`, `FolderAssetBrowserEntry`, `RootAssetBrowserEntry`) and it runs your callback against every entry it turns up. Those callbacks are where you catch events and respond to them as needed.

#### Checking Event Ownership

Worth noting: **Asset Browser** elements aren't the only things that travel through this drag-operations pipeline. Files and other drag-operation objects can raise drag events too. That's why you have to confirm a drag event you received actually belongs to your object before acting on it. Don't let your code assume yours is the object being dragged.

To run that check, look at the event's `isAccepted()` Boolean property. When the event has already been accepted, leave it alone. You can also gauge the event's status by inspecting the `mimeData` carried in `event->mimeData()` to settle whether to accept it.

The related code below is from `AzAssetBrowserRequestHandler.cpp`:

```
// If a listener with a higher priority has already claimed the event, do not touch it.
ViewportDragContext* viewportDragContext = azrtti_cast<ViewportDragContext*>(&context);
if ((!event) || (!event->mimeData()) || (event->isAccepted()) || (!viewportDragContext))
 {
    return false;
 }
```

The semantics behind Lumberyard's drag-and-drop system match those of the Qt drag and drop system. For more information, see [Drag and Drop] in the Qt documentation.

### 3. Customizing the Context Menu

Each time the context menu is called for, an EBus fires that listeners can latch onto to register extra actions on it. To put items on the context menu, watch the `AssetBrowserInteractionNotificationsBus::Handler` and implement `AddContextMenuActions`, as the example below shows.

```
// A notification that a context menu is about to be shown provides an opportunity to add actions to it.
virtual void AddContextMenuActions(QWidget* /*caller*/, QMenu* /*menu*/, const AZStd::vector<AssetBrowserEntry*>& /*entries*/) {};
```

### 4. Customizing File Open Behavior

The file-open behavior kicks in when you right- or double-click an asset in the **Asset Browser** or anywhere else in the UI. By default, the asset file just gets handed off to the operating system.

You can take over that behavior by deriving from the `AssetBrowserInteractionNotificationsBus::Handler` and implementing `AddSourceFileOpeners`, as in the code that follows.

```
virtual void AddSourceFileOpeners(const char* /*fullSourceFileName*/, const AZ::Uuid& /*sourceUUID*/, SourceFileOpenerList& /*openers*/) {}
```

What a source file opener delivers is the **Open with...** feature in the UI. When you've got more than one, you're free to return several source file openers.

The code below demonstrates adding source file openers.

```
void AssetBrowserContextProvider::AddSourceFileOpeners(const char* fullSourceFileName, const AZ::Uuid& sourceUUID, AzToolsFramework::AssetBrowser::SourceFileOpenerList& openers)
    {
        using namespace AzToolsFramework;
        // Get the details of the source file based on its UUID.
        if (const SourceAssetBrowserEntry* source = SourceAssetBrowserEntry::GetSourceByAssetId(sourceUUID))
        {
            // Specify actions to take when the source file is not handled.
            if (!HandlesSource(source))
            {
                return;
            }
        }
        // Create as many openers as you want. For each opener, specify a unique
        // identifier, an icon, and a Lambda function to call.
        openers.push_back({ "Lumberyard_FBX_Settings_Edit", "Edit Settings...", QIcon(), [this](const char* fullSourceFileNameInCallback, const AZ::Uuid& /*sourceUUID*/)
        {
            // sourceName must be an AZStd::string.
            AZStd::string sourceName(fullSourceFileNameInCallback);
            AssetImporterPlugin::GetInstance()->EditImportSettings(sourceName);
        } });
    }
```

Set up an opener this way and your opener — rather than the operating system — fields double-clicks and other file-open gestures.

#### Preventing the OS from Opening a Custom File

Even without supplying a file opener to take its place, you can stop the operating system from opening a source file. You might, for instance, want to keep the OS from opening a file in a custom format it can't make sense of. To pull this off, create an opener for the matching asset and give its callback a `nullptr`.
