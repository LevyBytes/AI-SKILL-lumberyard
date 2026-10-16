# Using the Dynamic Content Command Line

<a id="source-dynamic-content-build-new-paks"></a> <a id="source-dynamic-content-clear-dynamic-content"></a> <a id="source-dynamic-content-compare-bucket-content"></a> <a id="source-dynamic-content-create-new-manifest"></a> <a id="source-dynamic-content-generate-keys"></a>

Generate `.pak` files from whichever manifest files have changed.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--all`

(Optional) Upload all `.pak` files regardless of the results of the file check.
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.

### dynamic-content clear-dynamic-content

Wipe the bucket and table content.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes this argument:
+ `--all-versions`

(Optional) Remove all versions of the manifest and pak files.
+ `--noncurrent-versions`

(Optional) Remove all the noncurrent versions of dynamic content. Requires confirmation on the command line following the use of this command, unless `--confirm-deleting-noncurrent-versions` is also used.
+ `--confirm-deleting-noncurrent-versions`

(Optional) Confirm that you know this command will delete all the noncurrent versions of files in the content bucket, and that you will not be able to roll back any previous version after this operation. Useful for automation.

### dynamic-content compare-bucket-content

Match manifest content against the bucket by reading HEAD metadata.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes this argument:
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--manifest-version-id <manifest version ID>`

(Optional) Version of the standalone manifest pak. You can retrieve the available version ID's by using the `list-file-versions` command.

Defaults to the latest version.

### dynamic-content create-new-manifest

Build a brand-new manifest.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--manifest-name <manifest_name>`

Name of the new manifest.
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--target-platforms <target_OS> [<target_OS> ...]`

(Optional) Target operating systems for this new manifest (the default is all supported operating systems and devices).

### dynamic-content generate-keys

Produce a fresh public/private key pair for the dynamic content system to use.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes this argument:
+ `--key-name <key_name>`

The name of the key file to use.


Prerequisites: [owning command, object or section context](lmbr-aws-extensions.md).
