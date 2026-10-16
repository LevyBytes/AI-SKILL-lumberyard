# Dynamic Content Engineering Details: EBus Events

<a id="source-ebus-events"></a>

The Dynamic Content Cloud Gem ships an EBus API, some of whose calls are exposed to Lua. A basic top-level update request reads like this:

```
CloudCanvas::DynamicContent::DynamicContentRequestBus::BroadcastResult(
      requestSuccess,
      &CloudCanvas::DynamicContent::DynamicContentRequestBus::Events::RequestManifest, 
      manifestName);
```

`requestSuccess (bool)` – Specifies whether the request was successfully sent.

`manifestName (char*)` – Name of the manifest file (for example, `DynamicContentTest.json`). The system handles `.pak` file and operating system naming conventions (for example, `DynamicContentTest.shared.pak`).

**Requesting pak files without using manifest**
To ask for pak files without going through a manifest, use these API calls:

```
CloudCanvas::DynamicContent::DynamicContentRequestBus::BroadcastResult(
      requestSuccess, 
      &CloudCanvas::DynamicContent::DynamicContentRequestBus::Events::UpdateFileStatusList, 
      uploadRequests, 
      autoDownload);
```

`requestSuccess (bool)` – Specifies whether the request was successfully sent.

`uploadRequests (AZStd::vector<AZStd::string>)` – List of bucket keys.

`autoDownload (bool)` – Specify `true` to download files automatically.

```
CloudCanvas::DynamicContent::DynamicContentRequestBus::BroadcastResult(
      requestSuccess, 
      &CloudCanvas::DynamicContent::DynamicContentRequestBus::Events::UpdateFileStatus, 
      fileName, 
      autoDownload);
```

`requestSuccess (bool)` – Specifies whether the request was successfully sent.

`fileName (char*)` – Name of the pak file to request.

`autoDownload (bool)` – Specify `true` to download files automatically.


Prerequisites: [owning command, object or section context](manifest-file.md).
