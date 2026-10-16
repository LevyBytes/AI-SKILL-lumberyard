# Dynamic Content Engineering Details: Versioning Support, Manifest Received, Success

<a id="source-versioning-support"></a> <a id="source-manifest-received"></a> <a id="source-success"></a>

**Requesting pak files using versioned manifest**
With versioning turned on, ask for pak files through a manifest using these API calls:

```
CloudCanvas::DynamicContent::DynamicContentRequestBus::BroadcastResult(
      requestSuccess, 
      &CloudCanvas::DynamicContent::DynamicContentRequestBus::Events::RequestVersionedManifest, 
      manifestName, 
      versionId);
```

`requestSuccess (bool)` – Specifies whether the request was successfully sent.

`manifestName (char*)` – Name of the manifest file (for example, `DynamicContentTest.json`). The system handles `.pak` file and operating system naming conventions (for example, `DynamicContentTest.shared.pak`).

`versionId (char*)` – Version ID of the manifest. Uses the current active (public) version if not specified.

```
CloudCanvas::DynamicContent::DynamicContentRequestBus::BroadcastResult(
      requestSuccess, 
      &CloudCanvas::DynamicContent::DynamicContentRequestBus::Events::RequestVersionedFileStatus, 
      fileName, 
      outputFile, 
      versionId);
```

`requestSuccess (bool)` – Specifies whether the request was successfully sent.

`fileName (char*)` – Name of the pak file to request.

`outputFile (char*)` – Name of the output pak file.

`versionId (char*)` – Version ID of the file. Uses the current active (public) version if not specified.

**Requesting pak files without using manifest**
With versioning turned on, ask for files outside of a manifest using these API calls:

```
CloudCanvas::DynamicContent::DynamicContentRequestBus::BroadcastResult(
      requestSuccess, 
      &CloudCanvas::DynamicContent::DynamicContentRequestBus::Events::UpdateVersionedFileStatusList, 
      requestMap, 
      autoDownload);
```

`requestSuccess (bool)` – Specifies whether the request was successfully sent.

`requestMap (AZStd::unordered_map<AZStd::string, AZStd::string>)` – Map of file names to file version IDs.

`autoDownload (bool)` – Specify `true` to download files automatically.

```
CloudCanvas::DynamicContent::DynamicContentRequestBus::BroadcastResult(
      requestSuccess, 
      &CloudCanvas::DynamicContent::DynamicContentRequestBus::Events::UpdateVersionedFileStatus, 
      fileName, 
      autoDownload, 
      versionId);
```

`requestSuccess (bool)` – Specifies whether the request was successfully sent.

`fileName (char*)` – Name of the pak file to request.

`autoDownload (bool)` – Specify `true` to download files automatically.

`versionId (char*)` – Version ID of the file. Uses the current active (public) version if not specified.

### Manifest Received

When a manifest arrives — whether the fetch worked or not — the EBus events below fire.

#### Success

```
EBUS_EVENT(CloudCanvas::DynamicContent::DynamicContentRequestBus, ManifestUpdated, bucketName, bucketPrefix)
```

Once every `.pak` file has finished, a `RequestCompleted` event goes out.


Prerequisites: [owning command, object or section context](manifest-file.md).
