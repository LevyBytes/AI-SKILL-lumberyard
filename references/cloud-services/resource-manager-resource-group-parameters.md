# Resource Manager Resource Group Parameters

<a id="source-resource-manager-resource-group-parameters-resource-manager-in-depth-understanding-the-resource-manager-security-system-using-the-cloud-canvas-command-line-to-manage-roles-and-permissions-"></a> <a id="source-overview"></a> <a id="source-resource-manager-resource-group-parameters"></a> <a id="source-resource-manager-resource-group-parameters-1"></a> <a id="source-parameter-configuration"></a>

Cloud Canvas Resource Manager relies on AWS CloudFormation templates to spell out the AWS resources a project needs. Those AWS CloudFormation templates can carry parameters, whose values you supply at the point a template builds or refreshes a stack.

AWS CloudFormation template parameters come in handy when you want separate deployments of a resource group set up differently. You might, for example, configure an internal test instance of Amazon DynamoDB with lower throughput than a public one.

Work through the steps below to put AWS CloudFormation template parameters to use for your resource groups.

**To use template parameters**

1. [Define a parameter in the AWS CloudFormation template]. A default value for the parameter is required. Take care not to delete or alter the parameter definitions Cloud Canvas relies on (`ConfigurationBucket` or `ConfigurationKey`, for example).

1. [Reference the parameter] as you define a resource. Parameters can feed values into resource properties, including passing settings to Lambda functions by way of the Cloud Canvas [Custom::LambdaConfiguration](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-custom-resources.md#cloud-canvas-custom-resources-lambda-configuration) resource.

1. Reach for the `lmbr_aws parameter list`, `parameter set`, and `parameter clear` commands to view and set parameter values. These commands are covered later in this document.

1. Update (or create) the resource group stack with the `lmbr_aws resource-group upload` command, or click **Upload Resources** in the Cloud Canvas Resource Manager window inside Lumberyard Editor.

### Parameter Configuration

A project's parameter configuration is kept in a [**project-settings.json**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-deployments.md#cloud-canvas-project-settings) file object within the project's configuration bucket. The project's AWS CloudFormation stack template defines that bucket.

You can supply parameter values for one specific deployment or for every deployment by dropping the `*` wildcard in where a deployment name would go. The same goes for resource groups: use `*` in place of a resource group name to cover them all. When you give a parameter value for both a wildcard (`*`) entry and a named entry, the named entry's value overrides the wildcard's.

The table below lists the `lmbr_aws` commands for listing, setting, and clearing parameter values. Your project has to be initialized (that is, a project stack must already exist) before you can list, set, or clear parameter values. For how to use each, follow the matching links in the table.

****

| `lmbr_aws` command | Description |
| --- | --- |
| [parameter list](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-parameter-list) | Lists the parameters currently configured for your project. |
| [parameter set](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-parameter-set) | Sets parameter configuration for your project. |
| [parameter clear](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-parameter-clear) | Clears the specified parameter configuration for your project. |
