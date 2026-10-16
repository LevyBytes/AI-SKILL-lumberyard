# resource-group upload-resources (upload, update): resource-group upload-resources (upload, update)

<a id="source-resource-group-upload-resources-upload-update"></a>

Pushes an update to a resource group's AWS CloudFormation stack within a deployment. The `resource-group upload` and `resource-group update` forms work as stand-ins for `resource-group upload-resources`.

On top of the [Common Arguments](../common-arguments.md), the `resource-group upload` command recognizes the arguments below:
+ `--confirm-aws-usage` or `-C`

Optional. Records your awareness that this command provisions AWS resources you may be billed for and may take actions affecting permissions in your AWS account. Supplying it suppresses that confirmation prompt.
+ `--confirm-resource-deletion`

Optional. When the operation will permanently remove resources, records your acknowledgement and approval. Supplying it suppresses that confirmation prompt.
+ `--confirm-security-change`

Optional. Records your awareness that this command may apply security-related changes. Supplying it suppresses that confirmation prompt.
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. Names the deployment to update. Omit it and the default deployment is updated.
+ `--resource-group {resource-group-name}`, or `-r {resource-group-name}`

Required. Names the resource group to update. Omit it and every resource group in the deployment is updated.


Prerequisites: [common arguments and configuration](../common-arguments.md).
