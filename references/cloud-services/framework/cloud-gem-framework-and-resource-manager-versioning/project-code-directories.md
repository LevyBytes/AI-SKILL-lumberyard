# Cloud Gem Framework and Resource Manager Versioning: Project Code Directories, Project Templates, Sharing Code

<a id="source-project-code-directories"></a> <a id="source-project-templates"></a> <a id="source-sharing-code"></a>

Earlier on, the `\<project>\AWS\project-code` directory carried code for these Lambda functions:
+ `ProjectPlayerAccessTokenExchangeHandler`
+ `ProjectResourceHandler`
+ `ProjectServiceLambda`

This Lambda code used to be copied out of the `\dev\tools\lmbr_aws\AWSResourceManager\default-project-content\project-code` directory at the time the project was created.

That code now lives in the `\Gems\CloudGemFramework\vN\AWS\lambda-code\` directory, split into subdirectories by Lambda function.

**Note**
Injecting code into the project Lambda function by way of a `<gem>\AWS\project-code` or a `resource-group\<resource-group>\project-code` directory is no longer supported.

### Project Templates

These template files relocated to the `\Gems\CloudGemFramework\vN\ResourceManager\resource_manager\templates` directory.
+ `deployment-access-template.json`
+ `deployment-template.json`
+ `project-template.json`

Whenever the framework updates a stack, these templates serve as the base from which the project's real templates are built. After that it pushes the templates up to AWS CloudFormation.

**Note**
Beginning with Lumberyard 1.10, extension files let you tack resources onto each of these templates. The [Template Extension Files](../../resource-definitions/template-extension-files.md) topic has more.

### Sharing Code

A service API is added to a resource group by the `lmbr_aws cloud-gem-framework` [add-service-api-resources](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line-cgf.md#cloud-canvas-command-line-cgf-add-service-api-resources) command. Before Lumberyard version 1.10, it copied the service Lambda code that dispatches service API calls out of the `CloudGemFramework\AWS\resource-manager-code\default-resource-group-content\lambda-function-code` directory and into the resource group's `lambda-function-code` directory.

A general purpose code sharing mechanism arrived with version 1.10. It lets you ship one copy of the service API dispatch code across every Lambda function that needs it. The [Using Shared Code](../using-shared-code.md) topic has more.


Prerequisites: [owning command, object or section context](versioning-convention.md).
