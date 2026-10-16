# Resource Definitions: Template Extension Files, Code Directories, Lambda Code Directories, The project-code Directory

<a id="source-template-extension-files"></a> <a id="source-code-directories"></a> <a id="source-lambda-code-directories"></a> <a id="source-the-project-code-directory"></a>

Beginning with Lumberyard 1.10, the extension files below let you add resources to the project templates:
+ `deployment-access-template-extensions.json`
+ `deployment-template-extensions.json`
+ `project-template-extensions.json`

The extension files let you declare new outputs, metadata, and resources. Adding template parameters isn't supported.

To build extension files, lean on the `lmbr_aws` [project create-extension-template](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-project-create-extension-template) command. To produce a template file of a given type, pass the matching argument, as the examples below show.
+ To produce a `project-template-extensions.json` file, type:

```
  lmbr-aws project create-extension-template --project 
```
+ To produce a `deployment-template-extensions.json` file, type:

```
  lmbr-aws project create-extension-template --deployment
```
+ To produce a `deployment-access-template-extensions.json` file, type:

```
  lmbr-aws project create-extension-template --deployment-access
```

Within the base (nonextension) template files, when the `DependsOn` property of the `Custom::AccessControl` resource leaves out `AccessControl`, that property pulls in every resource declared in the extension files.

### Code Directories

Where code directories live and how they're named changed in Lumberyard 1.10. For details, see [Cloud Gem Framework and Resource Manager Versioning](../framework/cloud-gem-framework-and-resource-manager-versioning/versioning-convention.md).

### Lambda Code Directories

Beginning with Lumberyard 1.10, we suggest putting your Lambda code in `AWS\lambda-code\<lambda-name>` directories (for example, `dev\Gems\CloudGemPlayerAccount\AWS\lambda-code`) and your shared code in a `common-code` directory (for example, `dev\Gems\CloudGemPlayerAccount\AWS\common-code`).

In Lumberyard versions before 1.10, the code for a resource group's Lambda functions sat in an `AWS\lambda-function-code` directory. As of Lumberyard 1.10, leaning on `AWS\lambda-function-code` and `AWS\<lambda-name>-lambda-code` directories is no longer advised. A future release will drop support for them. Put your Lambda code in `AWS\lambda-code\<lambda-name>` directories instead.

The `shared-lambda-code` directory is likewise no longer advised. Support for it will be dropped in a future release as well. Reach for the more flexible `common-code` directory instead. For details, see [Using Shared Code](../framework/using-shared-code.md). For how to bring your projects and cloud gems up to version 1.0.0 of the Cloud Gem framework, see [Updating Projects and Cloud Gems to Version 1.0.0 of the Cloud Gem Framework](../framework/cloud-gem-framework-v1-migration/updating-existing-cloud-gem-projects.md).

### The project-code Directory

The `dev\Gems\CloudGemFramework\vN\AWS\project-code` subdirectory holds the source for the [AWS CloudFormation Custom Resource] handler used in the project's AWS CloudFormation templates. For background on custom resources, see [Custom Resources](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-custom-resources.md).

It also holds the code that runs the token-exchange stage when a player signs in. For details, see [Controlling Access to Resources](../controlling-access-to-resources.md).


Prerequisites: [owning command, object or section context](game-resource-definitions.md).
