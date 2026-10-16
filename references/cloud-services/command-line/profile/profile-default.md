# profile default: profile default

<a id="source-profile-default"></a>

Set, clear, or display the default AWS profile. The `profile default` command edits the `DefaultProfile` section of the [user\-settings\.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-user-settings) file. Starting with Lumberyard 1.15, the [Cloud Canvas cleanup tool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-administration-aws-resource-cleanup.md#cloud-canvas-administration-aws-resource-cleanup-tool) reads this setting to decide which AWS profile to use.

On top of the [Common Arguments](../common-arguments.md), the `profile default` command takes these arguments:
+ `--set {profile-name}`

Optional. Point the default for the current deployment at the AWS profile name you provide.
+ `--clear`

Optional. Clear the default profile.
+ `--show`

Optional. Display the default profile.


Prerequisites: [common arguments and configuration](../common-arguments.md).
