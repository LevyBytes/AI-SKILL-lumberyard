# resource-importer list-importable-resources: resource-importer list-importable-resources

<a id="source-resource-importer-list-importable-resources"></a>

Shows every supported resource that currently exists on AWS.

On top of the [Common Arguments](../common-arguments.md), the `resource-importer list-importable-resources` command recognizes the arguments below:
+ `--type {dynamodb|s3|lambda|sns|sqs}`

Required. The kind of AWS resource to list. Pick one of **dynamodb**, **s3**, **lambda**, **sns** or **sqs**.
+ `--region {region}`

Optional. The AWS region the resources live in. When a project stack exists, its region is the default.
**Note**
You may pass the `region` argument only to the `resource-importer list-importable-resources` and `project create` commands. For other `lmbr_aws` commands, override the AWS region by hand with the `--region-override` argument.

Prerequisites: [common arguments and configuration](../common-arguments.md).
