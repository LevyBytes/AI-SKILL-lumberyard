# Dynamic Content Engineering Details

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

### Dynamic Content Engineering Details

This page digs into the programmatic side of how dynamic content gets updated, covering manifest file details, Dynamic Content Cloud Gem EBus events, and the gem's service API. To read about the `lmbr_aws` CLI extensions the Dynamic Content Cloud Gem turns on, see [Using the Dynamic Content Command Line](cloud-canvas-cloud-gem-dc-lmbr-aws.md).

### Manifest File

By default, your Lumberyard install keeps the manifest file at `<GameFolder>/AWS/DynamicContent/DynamicContentManifest.json`.

A small sample manifest for the `SamplesProject` `DontDie` sample follows.

```
"Files": [
{
"hash": "3bebdb5bdb8cff74642e5f7f3dc4e900",
"outputRoot": "@user@",
"bucketPrefix": "static-data",
"keyName": "gameproperties.csv",
"cacheRoot": "@assets@",
"platformType": "",
"localFolder": "staticdata/csv"
}
]
```

The properties carried in the manifest file are laid out in the table below.

****

| Property | Description |
| --- | --- |
| hash | MD5 hash of the file. |
| outputRoot | Base output directory. |
| bucketPrefix | Prefix inside the bucket for the file |
| keyName | Name of the file key in the bucket, which will be appended to the beginning of the hash. The final key name has the format bucketPrefix/keyName. |
| cacheRoot | Root directory to search for copies of the outdated file asset. |
| platformType | Windows (pc), macOS (osx_gl), or Linux (linux). An empty value specifies all operating systems. |
| localFolder | Directory to write locally within the outputRoot. The full output has the format outputRoot/localFolder/keyName. |

### EBus Events

The Dynamic Content Cloud Gem ships an EBus API, some of whose calls are exposed to Lua. A basic top-level update request reads like this:

```
CloudCanvas::DynamicContent::DynamicContentRequestBus::BroadcastResult(
      requestSuccess,
      &CloudCanvas::DynamicContent::DynamicContentRequestBus::Events::RequestManifest,
      manifestName)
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

### Versioning Support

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

#### Failure

```
EBUS_EVENT(CloudCanvas::DynamicContent::DynamicContentRequestBus, ManifestFailed, bucketName, bucketPrefix, errorStr)
```

### Service API

Via Amazon API Gateway, the Dynamic Content Cloud Gem exposes API calls that the game client uses as well as the Cloud Gem Portal.

The portal's calls are listed in the tables that follow.

****

| Portal API Call | Description |
| --- | --- |
| /service/status GET | Returns the service's status. |
| /portal/info/{file_name} GET | Return detailed information about a specific file. This includes the file's name, staging status, staging start and end dates (optional), and parent (optional). |
| /portal/info/{file_name} DELETE | Request deletion of an existing item from the bucket and table. |
| /portal/content GET | Request the list of files to display in the web portal. |
| /portal/content DELETE | Request to deletion of all content from the bucket and staging table. |
| /portal/content POST | Request alteration of the staging settings on a provided list of files. |

The client's calls are listed in the table below.

****

| Client API Call | Description |
| --- | --- |
| /client/content POST | Request presigned URLs for a list of files, based on the provided version IDs. The active version will be returned if no version ID is specified. Returns the URLs or a failure message. |

### Using Amazon CloudFront

A speedy content delivery network (CDN), Amazon CloudFront builds on S3 to ship data to your customers securely, with low latency and high throughput, for an extra charge. The DynamicContent gem can make use of it. For a deeper look at Amazon CloudFront, read [the Amazon CloudFront documentation].

### Enable the CloudFront extension

Switching on the Amazon CloudFront feature means tacking on the deployment tag `content-distribution` as you create a deployment with **CloudGemDynamicContent** enabled:

lmbr_aws deployment create --deployment {deployment_name} --tags content-distribution

For how to stand up a project stack and a deployment stack from the CloudCanvas command line, read [Using the Cloud Canvas Command Line].

Applying that deployment tag tacks a few extra AWS resources onto your deployment stack, among them an Amazon CloudFront distribution and an S3 bucket. After the feature is on, every signed URL the DynamicContent gem produces is generated through Amazon CloudFront automatically.

### Create and upload CloudFront key pairs

Every AWS account you rely on to mint Amazon CloudFront signed URLs or signed cookies — that is, your trusted signers — needs an active Amazon CloudFront key pair of its own. Pairing DynamicContent with Amazon CloudFront depends on it. To learn how to make your own, read the AWS document [Creating Amazon CloudFront Key Pairs for Your Trusted Signers].

**Note that IAM users have no way to create Amazon CloudFront key pairs. Generating key pairs requires signing in with root credentials. For more on those, read [The AWS Account Root User].**

Once your key pairs are created and downloaded, push your private key up with the CLI command below:

lmbr_aws dynamic-content upload-cf-key --key-path {path_to_private_key} --deployment-name {deployment_to_use}

Your private key is expected to follow the `pk-<accountkey>.pem` naming pattern. It gets stored safely in an S3 bucket named `AccessBucket`.

### Invalidate files from CloudFront edge caches

Out of the box, Amazon CloudFront holds an Amazon S3 response in cache for 24 hours. When a request reaches an edge location that already served the Amazon S3 response inside that window, Amazon CloudFront returns the cached copy even though you've since changed the content in Amazon S3. The upshot is that you can receive stale content after uploading files under the same names.

As you refresh content, clear the cache for the files being changed by tacking the `--invalidate-existing-files` argument onto your CLI command:

lmbr_aws dynamic-content upload-manifest-content --manifest-path {path_to_manifest} --deployment-name {deployment_to_use} --staging-status {staging_status} --invalidate-existing-files

A single file's cached response can also be cleared with the CLI command below:

lmbr_aws dynamic-content invalidate-file --file-path {file_name_in_s3_bucket} --caller-reference {unique_identity}

`--caller-reference` takes a value of your choosing that uniquely tags an invalidation request. Amazon CloudFront leans on it to stop you from inadvertently sending the same request twice. Submit a second invalidation request carrying the same caller reference value, and — provided the rest of the request matches too — Amazon CloudFront skips creating a fresh invalidation request.
