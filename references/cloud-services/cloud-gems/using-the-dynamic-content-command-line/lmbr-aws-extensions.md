# Using the Dynamic Content Command Line

<a id="source-using-the-dynamic-content-command-line-managing-dynamic-content-packages"></a> <a id="source-overview"></a> <a id="source-using-the-dynamic-content-command-line"></a> <a id="source-using-the-dynamic-content-command-line-1"></a> <a id="source-lmbr_aws-extensions"></a> <a id="source-dynamic-content-add-file-to-pak"></a> <a id="source-dynamic-content-add-manifest-file"></a> <a id="source-dynamic-content-add-pak"></a>

Turning on the Dynamic Content Cloud Gem adds a related set of commands to the `lmbr_aws` CLI. With them you can refresh dynamic content as well as act on manifest files and buckets.

### lmbr_aws Extensions

Below are the `lmbr_aws` CLI commands that the Dynamic Content Cloud Gem makes available.

### dynamic-content add-file-to-pak

Place a chosen file into the named `.pak` file.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--file-name <file_name>`

File entry to add.
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--pak-file <pak_file>`

Pak file to add the file to.
+ `--platform-type <OS_type>`

(Optional) Operating system of the file entry to add.

### dynamic-content add-manifest-file

Register a file in the project's content manifest.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--file-name <filename>`

The name of the file, including the local directory (for example, `staticdata/csv/gameproperties.csv`, where local directory is `staticdata/csv/`.
+ `--cache-root <cache directory>`

(Optional) The reference for the local cache directory (for example, `@assets@`). The default is `@assets@`.
+ `--bucket-prefix <prefix>`

The bucket prefix under which to store the file in the content bucket.
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--output-root <default directory path>`

(Optional) The path of the default directory to which to write. The default is `@user@`.
+ `--platform-type <OS_type>`

(Optional) The type of operating system to which the asset belongs. The value defaults to the current operating system.

### dynamic-content add-pak

Register a fresh pak entry in the manifest.

On top of the [Common Arguments](../../command-line/common-arguments.md), this command takes these arguments:
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--pak-name <pak_name>`

Name of the pak (the final filename will be *&lt;pak-name&gt;*.*&lt;OS&gt;*.pak).
+ `--platform-type <OS_type>`

(Optional) The operating system type for the `.pak` file.
