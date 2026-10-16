# Using the Dynamic Content Command Line

<a id="source-dynamic-content-list-bucket-content"></a> <a id="source-dynamic-content-list-file-versions"></a> <a id="source-dynamic-content-migrate-staging-settings"></a> <a id="source-dynamic-content-remove-manifest-file"></a> <a id="source-dynamic-content-request-url"></a>

Show the manifest files sitting in the content bucket.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes this argument:
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--manifest-version-id <manifest version ID>`

(Optional) Version of the standalone manifest pak. You can retrieve the available version ID's by using the `list-file-versions` command.

Defaults to the latest version.

### dynamic-content list-file-versions

Show every version of a manifest or pak file in the content bucket, ordered newest-to-oldest by upload date.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--file-name <filename>`

(Optional) Name of the manifest or pak file.

### dynamic-content migrate-staging-settings

Carry existing staging settings over when content versioning gets switched on or off. The migration normally happens by itself during the deployment update, so you'd only reach for this command if that update fails.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--deployment-name <deployment name>`

(Optional) Name of the deployment for which staging settings should be migrated.

Defaults to the current active deployment.

### dynamic-content remove-manifest-file

Drop a file from the project's content manifest.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--file-name <filename>`

Drop a file from the project's content manifest. The file that gets removed is the one matching the `--file-name` value you passed to the `add-manifest-file` command.
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.

### dynamic-content request-url

Ask for a URL pointing at the file you name.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes this argument:
+ `--file-path <file_path>`

The file in the bucket.


Prerequisites: [owning command, object or section context](lmbr-aws-extensions.md).
