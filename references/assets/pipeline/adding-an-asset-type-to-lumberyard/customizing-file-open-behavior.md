# Adding An Asset Type To Lumberyard: 4. Customizing File Open Behavior, Preventing the OS from Opening a Custom File

<a id="source-4-customizing-file-open-behavior"></a> <a id="source-preventing-the-os-from-opening-a-custom-file"></a>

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

Prerequisites: [owning Adding An Asset Type To Lumberyard (part 2) context](asset-browser-event-ownership-and-menus.md), [DragAndDropEventsBus subscription, events and handler priority](../customizing-ui-interaction.md).
