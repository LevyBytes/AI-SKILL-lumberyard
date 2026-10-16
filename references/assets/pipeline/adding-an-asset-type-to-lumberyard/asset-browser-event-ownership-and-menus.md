# Adding An Asset Type To Lumberyard: Adding An Asset Type To Lumberyard, Checking Event Ownership, 3. Customizing the Context Menu

<a id="source-adding-an-asset-type-to-lumberyard-part-2"></a> <a id="source-checking-event-ownership"></a> <a id="source-3-customizing-the-context-menu"></a>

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


Prerequisites: [DragAndDropEventsBus subscription, events and handler priority](../customizing-ui-interaction.md).
