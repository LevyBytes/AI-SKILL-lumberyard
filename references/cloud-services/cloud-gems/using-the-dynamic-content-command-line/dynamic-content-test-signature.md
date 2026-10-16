# Using the Dynamic Content Command Line

<a id="source-dynamic-content-test-signature"></a> <a id="source-dynamic-content-update-manifest"></a> <a id="source-dynamic-content-update-target-platforms"></a> <a id="source-dynamic-content-upload-manifest-content"></a>

Check whether a base64 signature holds for the string you name.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--signature <signature>`

Base64 encoded signature.
+ `--to-sign <string_to_sign>`

The string to sign.

### dynamic-content update-manifest

Refresh the manifest with the current file hashes.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes this argument:
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.

### dynamic-content update-target-platforms

Change the target operating system on a manifest file.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--target-platforms <target_OS> [<target_OS> ...]`

(Optional) Updated target operating systems for this new manifest (the default is all supported operating systems and devices).

### dynamic-content upload-manifest-content

Refresh the manifest and push its changed content up to the content bucket.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--deployment-name <deployment name>`

(Optional) Which deployment to upload content to.

Defaults to the current active deployment.
+ `--staging-status <PUBLIC|PRIVATE|WINDOW>`

(Optional) Use PUBLIC to make the new content immediately public. Use WINDOW with `start-date` and `end-date` to specify a range during which the content will be publicly available.

Defaults to PRIVATE.
+ `--start-date <start_date>`

(Optional) Start date value for windowed staging. Use NOW or UTC date/time in the format `"Jan 15 2021 14:30"`.
+ `--end-date <end_date>`

(Optional) End date value for windowed staging. Use NEVER or UTC date/time in the format `"Jan 31 2021 14:30"`.
+ `--signing`

(Optional) Add file signatures to the content table for client side verification.

Defaults to no signature.
+ `--invalidate-existing-files`

(Optional) Invalidate existing files with the same name in the CloudFront edge cache. Only effective if dynamic content is delivered via CloudFront. For details on using this service with dynamic content, see the topic on [Using Amazon CloudFront](../dynamic-content-engineering-details/failure.md).

Defaults to no invalidation.
+ `--replace`

(Optional) Removes older versions when a new version has been uploaded.
+ `--all`

(Optional) Updates all content in the manifest regardless of whether it appears to have been updated already.


Prerequisites: [owning command, object or section context](lmbr-aws-extensions.md).
