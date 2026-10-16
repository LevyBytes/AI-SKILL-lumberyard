# Using the Dynamic Content Command Line

<a id="source-dynamic-content-set-staging-status"></a> <a id="source-dynamic-content-show-manifest"></a> <a id="source-dynamic-content-show-signature"></a> <a id="source-dynamic-content-suspend-versioning"></a>

Set the staging status on the file you name.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--file-path <file_path>`

The file in the bucket.
+ `--version-id <version_id>`

(Optional) Version ID of the file.

Defaults to the latest version.
+ `--staging-status <PUBLIC|PRIVATE|WINDOW>`

Use PUBLIC to make the file immediately public. Use WINDOW with `start-date` and `end-date` to specify a range during which the file will be publicly available.
+ `--start-date <start_date>`

(Optional) Start date value for windowed staging. Use NOW or UTC date/time in the format `"Jan 15 2021 14:30"`.
+ `--end-date <end_date>`

(Optional) End date value for windowed staging. Use NEVER or UTC date/time in the format `"Jan 31 2021 14:30"`.
+ `--include-children`

(Optional) Set the staging status for all the children paks.

Defaults to false.

**Warning**
A race condition can arise if one machine updates a file's staging status at the very moment another machine uploads a new version of that same file carrying a different staging status. The file may then settle on a staging status you didn't expect. Heading this off is why you should pass the version ID whenever you run the `set-staging-status` command.

### dynamic-content show-manifest

Print every entry in the content manifest.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--file-name <filename>`

(Optional) The file entry (local directory + key) to show.
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--manifest-version-id <manifest version ID>`

(Optional) Version of the standalone manifest pak. You can retrieve the available version ID's by using the `list-file-versions` command.

Defaults to the latest version.
+ `--platform-type <OS_type>`

(Optional) The operating system type of the file to list.
+ `--section <section>`

(Optional) Section to show (`Paks` or `Files`).

### dynamic-content show-signature

Display the signature that would be generated for a file you name.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes this argument:
+ `--file-name <file_name>`

(Optional) The filename for which to show the signature.

### dynamic-content suspend-versioning

Halt dynamic content versioning.

Bear in mind that suspending versioning won't turn the versioned S3 bucket back into an unversioned one. Objects already there stay as they are after the suspension, but the S3 bucket quits piling up new versions of the same object.

To pick versioning back up, follow the steps under [Enabling dynamic content versioning](../updating-dynamic-content.md) on an existing deployment.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--deployment-name <deployment name>`

(Optional) Name of the deployment for which versioning should be suspended.

Defaults to the current active deployment.
+ `--confirm-versioning-suspension`

(Optional) Confirms that you know this command will suspend content versioning, and that you need to re-enable and update the deployment to resume versioning. Useful for automation.


Prerequisites: [owning command, object or section context](lmbr-aws-extensions.md).
