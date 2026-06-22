# Using The Dynamic Content Command Line, Managing Dynamic Content Packages

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using the Dynamic Content Command Line; Managing Dynamic Content Packages.

## Using the Dynamic Content Command Line

### Using the Dynamic Content Command Line

Turning on the Dynamic Content Cloud Gem adds a related set of commands to the `lmbr_aws` CLI. With them you can refresh dynamic content as well as act on manifest files and buckets.

### lmbr_aws Extensions

Below are the `lmbr_aws` CLI commands that the Dynamic Content Cloud Gem makes available.

### dynamic-content add-file-to-pak

Place a chosen file into the named `.pak` file.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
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

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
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

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--pak-name <pak_name>`

Name of the pak (the final filename will be *<pak-name>*.*<OS>*.pak).
+ `--platform-type <OS_type>`

(Optional) The operating system type for the `.pak` file.

### dynamic-content build-new-paks

Generate `.pak` files from whichever manifest files have changed.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
+ `--all`

(Optional) Upload all `.pak` files regardless of the results of the file check.
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.

### dynamic-content clear-dynamic-content

Wipe the bucket and table content.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes this argument:
+ `--all-versions`

(Optional) Remove all versions of the manifest and pak files.
+ `--noncurrent-versions`

(Optional) Remove all the noncurrent versions of dynamic content. Requires confirmation on the command line following the use of this command, unless `--confirm-deleting-noncurrent-versions` is also used.
+ `--confirm-deleting-noncurrent-versions`

(Optional) Confirm that you know this command will delete all the noncurrent versions of files in the content bucket, and that you will not be able to roll back any previous version after this operation. Useful for automation.

### dynamic-content compare-bucket-content

Match manifest content against the bucket by reading HEAD metadata.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes this argument:
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--manifest-version-id <manifest version ID>`

(Optional) Version of the standalone manifest pak. You can retrieve the available version ID's by using the `list-file-versions` command.

Defaults to the latest version.

### dynamic-content create-new-manifest

Build a brand-new manifest.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
+ `--manifest-name <manifest_name>`

Name of the new manifest.
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--target-platforms <target_OS> [<target_OS> ...]`

(Optional) Target operating systems for this new manifest (the default is all supported operating systems and devices).

### dynamic-content generate-keys

Produce a fresh public/private key pair for the dynamic content system to use.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes this argument:
+ `--key-name <key_name>`

The name of the key file to use.

### dynamic-content list-bucket-content

Show the manifest files sitting in the content bucket.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes this argument:
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--manifest-version-id <manifest version ID>`

(Optional) Version of the standalone manifest pak. You can retrieve the available version ID's by using the `list-file-versions` command.

Defaults to the latest version.

### dynamic-content list-file-versions

Show every version of a manifest or pak file in the content bucket, ordered newest-to-oldest by upload date.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
+ `--file-name <filename>`

(Optional) Name of the manifest or pak file.

### dynamic-content migrate-staging-settings

Carry existing staging settings over when content versioning gets switched on or off. The migration normally happens by itself during the deployment update, so you'd only reach for this command if that update fails.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
+ `--deployment-name <deployment name>`

(Optional) Name of the deployment for which staging settings should be migrated.

Defaults to the current active deployment.

### dynamic-content remove-manifest-file

Drop a file from the project's content manifest.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
+ `--file-name <filename>`

Drop a file from the project's content manifest. The file that gets removed is the one matching the `--file-name` value you passed to the `add-manifest-file` command.
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.

### dynamic-content request-url

Ask for a URL pointing at the file you name.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes this argument:
+ `--file-path <file_path>`

The file in the bucket.

### dynamic-content set-staging-status

Set the staging status on the file you name.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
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

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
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

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes this argument:
+ `--file-name <file_name>`

(Optional) The filename for which to show the signature.

### dynamic-content suspend-versioning

Halt dynamic content versioning.

Bear in mind that suspending versioning won't turn the versioned S3 bucket back into an unversioned one. Objects already there stay as they are after the suspension, but the S3 bucket quits piling up new versions of the same object.

To pick versioning back up, follow the steps under [Enabling dynamic content versioning](cloud-canvas-cloud-gem-dc-updating.md#dynamic-content-versioning-enable) on an existing deployment.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
+ `--deployment-name <deployment name>`

(Optional) Name of the deployment for which versioning should be suspended.

Defaults to the current active deployment.
+ `--confirm-versioning-suspension`

(Optional) Confirms that you know this command will suspend content versioning, and that you need to re-enable and update the deployment to resume versioning. Useful for automation.

### dynamic-content test-signature

Check whether a base64 signature holds for the string you name.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
+ `--signature <signature>`

Base64 encoded signature.
+ `--to-sign <string_to_sign>`

The string to sign.

### dynamic-content update-manifest

Refresh the manifest with the current file hashes.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes this argument:
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.

### dynamic-content update-target-platforms

Change the target operating system on a manifest file.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
+ `--manifest-path <manifest_path>`

(Optional) Path and filename of the manifest file to use. You can specify either a full path or a filename that exists in the folder `game\DynamicContent\Manifests\`.

Defaults to `game\DynamicContent\Manifests\default.json`.
+ `--target-platforms <target_OS> [<target_OS> ...]`

(Optional) Updated target operating systems for this new manifest (the default is all supported operating systems and devices).

### dynamic-content upload-manifest-content

Refresh the manifest and push its changed content up to the content bucket.

On top of the [Common Arguments](cloud-canvas-command-line.md#cloud-canvas-command-line-common-arguments), this command takes these arguments:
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

(Optional) Invalidate existing files with the same name in the CloudFront edge cache. Only effective if dynamic content is delivered via CloudFront. For details on using this service with dynamic content, see the topic on [Using Amazon CloudFront](cloud-canvas-cloud-gem-dc-engineering.md#cloud-canvas-cloud-gem-dc-engineering-cloudfront).

Defaults to no invalidation.
+ `--replace`

(Optional) Removes older versions when a new version has been uploaded.
+ `--all`

(Optional) Updates all content in the manifest regardless of whether it appears to have been updated already.

## Managing Dynamic Content Packages

### Managing Dynamic Content Packages

With the Dynamic Content Cloud Gem, refreshing the content your customers see becomes straightforward. Once a title has shipped, you can push fresh content without going through an app resubmission or the usual patching routine. The gem gives you a framework for bundling stale assets into manifests. Related assets can be collected together into `.pak` files (which are `.zip` files), and you then deliver those files to players on whatever schedule or rules suit you.

### Prerequisites

The following conditions must be in place before you work with the Dynamic Content Cloud Gem:
+ Your Lumberyard Editor project needs the Dynamic Content Cloud Gem turned on (in the Project Configurator, choose **Cloud Gem Dynamic Content**).
+ A project stack must already exist in [Cloud Canvas Resource Manager](cloud-canvas-ui-rm-overview.md).
+ A deployment stack must already exist in Cloud Canvas Resource Manager.
+ The dynamic content packages holding your updates must already be built. See [Using Dynamic Content Manager](cloud-canvas-cloud-gem-dc-manager.md) for the details.
+ The Cloud Gem Portal must be open. Within Lumberyard Editor, click **AWS**, **Open Cloud Gem Portal**.

**To view packages in the Dynamic Content Gem Portal**

1. From the Cloud Gem Portal welcome screen, choose either **Cloud Gems** or **View all Cloud Gems**.

1. Within the list of active cloud gems, hover over the Dynamic Content Gem's thumbnail.

The thumbnail reports how many files the gem holds along with the cloud API's state (either **Online** or **Offline**). That online indicator is driven by an API Gateway request made to the Dynamic Content Cloud Gem.

1. Select the thumbnail. Allow a few seconds for the dynamic content to render while the AWS resources finish loading.

Once loaded, the page lists every package (the `.pak` files) you previously added through **Dynamic Content Manager**.

### Dynamic Content Package Stages

Distinct deployment stacks let you manage separate release workflows. To support that, the Dynamic Content Cloud Gem presently recognizes the publishing stages below.
+ **Private** – The game client never pulls these packages down. Whenever you push fresh or modified content up to the cloud through **Dynamic Content Manager**, both your packages and the manifest land in the **Private** stage first. That gives you control over exactly when and how releases reach your customers.
+ **Scheduled** – The game client downloads these packages only when a set date and time condition is met.
+ **Public** – Anyone using the deployment can obtain these packages.

These stages give you one more safeguard against accidentally shipping dynamic content to your players.

### Package Nesting

Manifest and package entries appear within each stage. The nesting of packages follows whatever hierarchy you set up at creation time. The example below shows two root-level manifest packages marked in yellow, each carrying a single child asset package marked in gold.

The icons beside each package name indicate which actions you can take on that package.

****

| Icon | Description |
| --- | --- |
|  | Root level packages can be edited or deleted. |
|  | Child packages can only be deleted. |

### Editing Packages

Dragging a root-level package from one stage and dropping it onto another is what kicks off an edit.

Once you begin editing a package, its **Transition**, **Scheduling**, and **Package Children** become adjustable, as shown in the image that follows.
+ **Transition** – Pick the destination stage the package should move into.
+ **Scheduling** – Mark packages as `scheduled` or `indefinite`. A package in the public stage cannot carry a date and is always indefinite.
+ **Package Children** – Choose which of the root package's children should travel along with this transition.

Every child accompanies the root package by default. Clearing a child's selection leaves it orphaned in its current stage, where the game client can no longer see it.

### Deleting Packages

When a root package is removed, its children turn into orphans that the game client can no longer see. For that reason, deleting a package brings up the confirmation prompt below.

### Displaying Package Metadata

Clicking the area beside a package name displays that package's metadata. The metadata then shows up along the bottom edge of the browser.
