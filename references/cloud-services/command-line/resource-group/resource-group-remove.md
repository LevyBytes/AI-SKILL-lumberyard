# resource-group remove: resource-group remove

<a id="source-resource-group-remove"></a>

**Note**
How this command behaves changed in Lumberyard 1.11. We now steer you toward the [cloud-gem disable](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-cloud-gem-disable) and [resource-group disable](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-resource-group-disable) commands instead; this one is deprecated.

Starting with Lumberyard 1.11, the `resource-group remove` command behaves like this:
+ When a cloud gem supplies the group named in `--resource-group`, the cloud gem gets disabled. That matches what the `lmbr_aws cloud-gem disable` command does.
+ When no cloud gem supplies the group, the group itself gets disabled. That matches what the `lmbr_aws resource-group disable` command does.

On top of the [Common Arguments](../common-arguments.md), the `resource-group remove` command recognizes the following argument:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. Names the resource group or cloud gem to disable.


Prerequisites: [common arguments and configuration](../common-arguments.md).
