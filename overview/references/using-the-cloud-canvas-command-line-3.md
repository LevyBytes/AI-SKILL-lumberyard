# Using The Cloud Canvas Command Line (part 3)

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

Produces an extension template you can use to layer extra project, deployment, or deployment-access resources alongside the existing `project-template.json`, `deployment-template.json`, or `deployment-access-template.json` files.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), `project create-extension-template` recognizes the arguments below:
+ `--project`

Optional. Writes a `project-template-extensions.json` file into the project directory.
+ `--deployment`

Optional. Writes a `deployment-template-extensions.json` file into the project directory.
+ `--deployment-access`

Optional. Writes a `deployment-access-template-extensions.json` file into the project directory.

#### project delete

Tears down the AWS CloudFormation stack that holds the resources for your project. Every deployment belonging to the project has to be removed before the project stack itself can go. Once the project stack is gone, you have to stand up a fresh project stack before AWS CloudFormation resource manager is available for the project again.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), `project delete` recognizes the following argument:
+ `--confirm-resource-deletion`

Optional. Records that you accept and approve the permanent removal of resources by the operation. Leave this off and you are asked to confirm that the operation should finish. Supplying it suppresses that confirmation prompt.

Stacks that declare Amazon S3 buckets holding data cannot be removed by AWS CloudFormation. So that project stacks remain deletable, the configuration bucket is given a `DeletionPolicy` of `Retain` in the `project-template.json` file, which keeps AWS CloudFormation from dropping the bucket when the project stack is torn down. Once the project stack is gone, the command empties the configuration bucket of every object and then removes the bucket itself.

**Note**
Check, before running the `project delete` command, that the default AWS credentials in the `~/.aws/credentials` file on your local disk match the ones configured in the Cloud Canvas **Credentials Manager**. A mismatch can keep the project from being deleted cleanly. After a project stack deletion fails, the [Cloud Canvas Cleanup Tool](cloud-canvas-administration-aws-resource-cleanup.md#cloud-canvas-administration-aws-resource-cleanup-using-the-cloud-canvas-cleanup-tool) can clear away any leftover resources.

#### project list-resources

Shows every resource tied to the project.

#### project update, project upload

Pushes an update to the project's AWS CloudFormation stack. The `project upload` form works as a stand-in for `project update`.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), `project update` recognizes the arguments below:
+ `--confirm-aws-usage` or `-C`

Optional. Records your awareness that this command provisions AWS resources you may be billed for and may take actions affecting permissions in your AWS account. Supplying it suppresses that confirmation prompt.
+ `--confirm-resource-deletion`

Optional. When the operation will permanently remove resources, records your acknowledgement and approval. Leave it off and you are asked to confirm that the operation should finish. Supplying it suppresses that confirmation prompt.

##### How `project update` works

Running the project update command carries out these tasks:

1. Sends the [project-template.json](cloud-canvas-resource-definitions.md#cloud-canvas-project-template) file together with a zipped copy of the [project-code subdirectory](cloud-canvas-resource-definitions.md#cloud-canvas-project-code-subdirectory) contents up to the [Configuration Bucket](cloud-canvas-resource-deployments.md#cloud-canvas-configuration-bucket).

1. Runs an AWS CloudFormation stack update from the uploaded `project-template.json` file. The Lambda function resources declared by `project-template.json` are built from the `project-code.zip` file.

**Note**
A missing `dev\{game}\AWS\local-project-settings.json` file, or one lacking a valid `ProjectStackId` property, causes the `project update` command to fail.

#### project update-framework-version

Bumps a project's Cloud Gem framework version.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), `project update-code` recognizes the arguments below:
+ `--confirm-aws-usage` or `-C`

Optional. Records your awareness that the `deployment create` command provisions AWS resources you may be billed for and may take actions affecting permissions in your AWS account. Supplying it suppresses that confirmation prompt.
+ `--confirm-resource-deletion`

Optional. Acknowledges that the resources belonging to the named deployment will be permanently removed by the command. Leave it off and a confirmation prompt appears.
+ `--confirm-security-change`

Optional. Records your awareness that this command may apply security-related changes. Supplying it suppresses that confirmation prompt.

To learn more, refer to [Applying Framework Updates to a Project](cloud-canvas-cgf-rm-versioning.md#cloud-canvas-cgf-rm-versioning-applying-framework-updates).

### `resource-group` Commands

Use the `lmbr_aws resource-group` commands to administer the resource groups within your Cloud Canvas project.

#### resource-group add

**Note**
How this command behaves changed in Lumberyard 1.11. We now steer you toward the [resource-group enable](#cloud-canvas-command-line-resource-group-enable) and [cloud-gem create](#cloud-canvas-command-line-cloud-gem-create) commands instead; this one is deprecated. Project-local resource groups were deprecated in favor of cloud gems as of Lumberyard 1.11. Since cloud gems can be reused, we suggest reaching for them rather than local resource groups.

Starting with Lumberyard 1.11, the `resource-group add` command behaves like this:
+ When the group named by `--resource-group` exists but is currently disabled, it gets enabled. That matches what the `lmbr_aws resource-group enable` command does.
+ When the group does not yet exist, `lmbr_aws cloud-gem create` is invoked to set up a new resource group inside a cloud gem. The `--resource-group {resource-group-name}` parameter supplies the cloud gem's name.
  + The new gem starts out empty by default, which lines up with the `--initial-content no-resources` option of the `cloud-gem create` command.
  + Pass `--include-example-resources` and you get the equivalent of the `cloud-gem create` command's `--initial-content api-lambda-dynamodb` option.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), `resource-group add` recognizes the following argument:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. Names an existing resource group to enable. When no group by that name exists, it instead names the cloud gem and resource group to be built.
+ `--gem {gem-path}`

Optional. Searches for the resource group definition under `Gems\group\AWS` or `gem-path\AWS`.
+ `--include-example-resources`

Optional. Stands in for the `--initial-content api-lambda-dynamodb` option of the [cloud-gem create](#cloud-canvas-command-line-cloud-gem-create) command.

#### resource-group disable

Turns off a resource group so you can debug. This command arrived in Lumberyard 1.11.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), `resource-group disable` recognizes the following argument:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. Names the resource group to disable.

Whenever a cloud gem is turned on for a project, all of its resource groups come on as well. Turning off a resource group has these effects:
+ Resources that the disabled group defines are not built in AWS when a deployment is created.
+ Resources the disabled group previously defined are taken away when a deployment is updated.
+ The group's name is recorded in the project's `local-project-settings.json` file list of disabled resource groups.

**Note**
Before Lumberyard 1.11, the `local-project-settings.json` file tracked which resource groups were *enabled*. Because every resource group of a cloud gem turns on when the gem is enabled, recording only the disabled groups makes them simpler to spot.

In most cases, disabling the cloud gem that supplies a resource group beats disabling the group on its own. For that reason, treat the `resource-group disable` command as a debugging or testing aid only. The `lmbr_aws resource-group enable` command brings a disabled group back.

#### resource-group enable

Turns a resource group back on. This command arrived in Lumberyard 1.11.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `resource-group disable` command recognizes the following argument:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. Names the resource group to enable.

#### resource-group list

Shows every resource group present in the local deployment template and in the deployment currently selected in AWS.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `resource-group list` command recognizes the following argument:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. Names the deployment whose resource groups should be listed. Omit it and the default deployment is used.

Example output:

```
Name            Status           Reason                                                                           Timestamp          Id
--------------  ---------------  -------------------------------------------------------------------------------  -----------------  --------------------------------------------------------------------------------------------------------------------------------------------------
AnotherResourceGroup  CREATE_PENDING   Resource is defined in the local deployment template but does not exist in AWS.
HelloWorld      CREATE_COMPLETE                                                                                   03/04/16 18:42:57  arn:aws:cloudformation:us-east-2:<ACCOUNTID>:stack/foo-hw-Development-ZDLXUB7FKR94-HelloWorld-WSGZ15EUWX52/9b909d20-e238-11e5-a98d-50fae987c09a
```

#### resource-group list-resources

Shows every resource tied to the project.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `resource-group list-resources` command recognizes the arguments below:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. Names the deployment whose resources should be listed. Omit it and all of the project's resources are listed.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Optional. Names the resource group whose resources should be listed. When you give this, `deployment` is required as well. Omit it and every deployment or project resource is listed.

#### resource-group remove

**Note**
How this command behaves changed in Lumberyard 1.11. We now steer you toward the [cloud-gem disable](#cloud-canvas-command-line-cloud-gem-disable) and [resource-group disable](#cloud-canvas-command-line-resource-group-disable) commands instead; this one is deprecated.

Starting with Lumberyard 1.11, the `resource-group remove` command behaves like this:
+ When a cloud gem supplies the group named in `--resource-group`, the cloud gem gets disabled. That matches what the `lmbr_aws cloud-gem disable` command does.
+ When no cloud gem supplies the group, the group itself gets disabled. That matches what the `lmbr_aws resource-group disable` command does.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `resource-group remove` command recognizes the following argument:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. Names the resource group or cloud gem to disable.

#### resource-group upload-resources (upload, update)

Pushes an update to a resource group's AWS CloudFormation stack within a deployment. The `resource-group upload` and `resource-group update` forms work as stand-ins for `resource-group upload-resources`.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `resource-group upload` command recognizes the arguments below:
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

### `resource-importer` Commands

The `lmbr_aws resource-importer` commands let you list AWS resource definitions and bring them into your Cloud Canvas project.

#### resource-importer import-resource

Brings a resource into a resource group.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `resource-importer import-resource` command recognizes the arguments below:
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

#### resource-importer list-importable-resources

Shows every supported resource that currently exists on AWS.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `resource-importer list-importable-resources` command recognizes the arguments below:
+ `--type {dynamodb|s3|lambda|sns|sqs}`

Required. The kind of AWS resource to list. Pick one of **dynamodb**, **s3**, **lambda**, **sns** or **sqs**.
+ `--region {region}`

Optional. The AWS region the resources live in. When a project stack exists, its region is the default.
**Note**
You may pass the `region` argument only to the `resource-importer list-importable-resources` and `project create` commands. For other `lmbr_aws` commands, override the AWS region by hand with the `--region-override` argument.
