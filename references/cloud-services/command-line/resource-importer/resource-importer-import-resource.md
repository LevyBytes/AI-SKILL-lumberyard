# resource-importer import-resource: resource-importer import-resource

<a id="source-resource-importer-import-resource"></a>

Brings a resource into a resource group.

On top of the [Common Arguments](../common-arguments.md), the `resource-importer import-resource` command recognizes the arguments below:
+ `--type {dynamodb|s3|lambda|sns|sqs}`

Optional. The kind of AWS resource to bring in. Pick one of **dynamodb**, **s3**, **lambda**, **sns** or **sqs**.
+ `--arn ARN`

Required. The ARN of the AWS resource to bring in.
+ `--resource-name {resource-name}`

Required. The name to give the imported resource.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. The resource group to import into.
+ `--download`

Optional. When set, pulls down the contents of the Amazon S3 bucket.


Prerequisites: [common arguments and configuration](../common-arguments.md).
