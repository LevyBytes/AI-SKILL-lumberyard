# resource-group add: resource-group add

<a id="source-resource-group-add"></a>

**Note**
How this command behaves changed in Lumberyard 1.11. We now steer you toward the [resource-group enable](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-resource-group-enable) and [cloud-gem create](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-cloud-gem-create) commands instead; this one is deprecated. Project-local resource groups were deprecated in favor of cloud gems as of Lumberyard 1.11. Since cloud gems can be reused, we suggest reaching for them rather than local resource groups.

Starting with Lumberyard 1.11, the `resource-group add` command behaves like this:
+ When the group named by `--resource-group` exists but is currently disabled, it gets enabled. That matches what the `lmbr_aws resource-group enable` command does.
+ When the group does not yet exist, `lmbr_aws cloud-gem create` is invoked to set up a new resource group inside a cloud gem. The `--resource-group {resource-group-name}` parameter supplies the cloud gem's name.
  + The new gem starts out empty by default, which lines up with the `--initial-content no-resources` option of the `cloud-gem create` command.
  + Pass `--include-example-resources` and you get the equivalent of the `cloud-gem create` command's `--initial-content api-lambda-dynamodb` option.

On top of the [Common Arguments](../common-arguments.md), `resource-group add` recognizes the following argument:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. Names an existing resource group to enable. When no group by that name exists, it instead names the cloud gem and resource group to be built.
+ `--gem {gem-path}`

Optional. Searches for the resource group definition under `Gems\group\AWS` or `gem-path\AWS`.
+ `--include-example-resources`

Optional. Stands in for the `--initial-content api-lambda-dynamodb` option of the [cloud-gem create](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-cloud-gem-create) command.


Prerequisites: [common arguments and configuration](../common-arguments.md).
