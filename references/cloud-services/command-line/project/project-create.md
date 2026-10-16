# project create: project create, How `project create` Works

<a id="source-project-create"></a> <a id="source-how-project-create-works"></a>

Stand up Cloud Canvas resource management for a Lumberyard project. That means laying down a set of default [Resource Definitions](../../resource-definitions/game-resource-definitions.md) in the `dev\game\AWS` directory plus an AWS CloudFormation stack that holds whatever resources the resource manager draws on when administering your game's resources.

On top of the [Common Arguments](../common-arguments.md), the `project create` command takes these arguments:
+ `--stack-name {stack-name}`

Optional. The name given to the project's AWS CloudFormation stack. Defaults to the name of the *{game}* directory.
+ `--confirm-aws-usage` or `-C`

Optional. Acknowledges that this command will create AWS resources you might be billed for and may take actions that affect permissions in your AWS account. Supply this argument to turn off the related confirmation prompt.
+ `--files-only`

Optional. Writes the default configuration data into the `{game}\AWS` directory and quits. That directory must either be empty or not exist.
+ `--region {region}`

Required. The AWS region the project stack will be created in.
**Note**
The `region` argument works only with the `project create` and `resource-importer list-importable-resources` commands. To override the AWS region by hand in other `lmbr_aws` commands, use `--region-override`.
+ `--admin-roles`

Optional. Creates the `ProjectOwner` and `ProjectAdmin` roles. The default is to create these roles unless `--no-admin-roles` is used. For more about these roles, see [Cloud Canvas Built-In Roles and Policies](../../cloud-canvas-built-in-roles-and-policies/built-in-roles.md).
+ `--no-admin-roles`

Optional. Skips creating the `ProjectOwner` and `ProjectAdmin` roles. Recommended unless you actually need those roles.

##### How `project create` Works

These are the tasks the `project create` command carries out:

****

1. Builds the project's AWS CloudFormation stack from a bootstrap template that defines nothing but the [Configuration Bucket](../../resource-deployments/configuration-bucket.md) resource.

1. Uploads the [project-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-project-template) file along with a zipped copy of the [project-code subdirectory](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-project-code-subdirectory) into the [Configuration Bucket](../../resource-deployments/configuration-bucket.md).

1. Uses that uploaded `project-template.json` file to run an AWS CloudFormation stack update. The `project-code.zip` file supplies the Lambda function resources the `project-template.json` file defines.

**Note**
When the `{root}\{game}\AWS` directory is empty or missing, `project create` makes the directory if needed and copies the contents of the `dev\Tools\lmbr_aws\AWSResourceManager\default-project-content` directory into it.
Where a stack carrying the chosen name is already present under the configured AWS account plus region, `project create` fails. Should that occur, supply the `--stack` argument so the project stack ends up with a different name.
`project create` fails when the `dev\{game}\AWS\local-project-settings.json` file holds a non-empty `ProjectStackId` property. At first the `ProjectStackId` property isn't there in `local-project-settings.json`. Once the project stack is built in step 1, the `ProjectStackId` property is written into the file and holds the project's AWS CloudFormation stack ID.
Should the stack update in step 2 fail on its first try, retry with the `project upload` command.


Prerequisites: [common arguments and configuration](../common-arguments.md).
