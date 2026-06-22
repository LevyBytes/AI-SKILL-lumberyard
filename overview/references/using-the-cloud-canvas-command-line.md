# Using The Cloud Canvas Command Line (part 1)

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

### Using the Cloud Canvas Command Line

For working with AWS resources, Cloud Canvas ships the `\dev\lmbr_aws.cmd` command line tool. Under the hood it runs Python code that sits in the `\dev\Tools\lmbr_aws` directory.

Notes
+  Some `lmbr_aws` commands were renamed in Lumberyard 1.9. For the old commands paired with their newer equivalents, see [Command Reorganization](cloud-canvas-command-line-revision.md).
+ For how to use the Dynamic Content Cloud Gem `lmbr_aws` commands to refresh dynamic content, see [Using the Dynamic Content Command Line](cloud-canvas-cloud-gem-dc-lmbr-aws.md).
+ For `lmbr_aws` commands covering the Cloud Gem Portal and the cloud gem framework, see [Using the Cloud Gem Framework Command Line](cloud-canvas-command-line-cgf.md).
+ For `lmbr_aws` commands that handle roles and permissions, see [Using the Cloud Canvas Command Line to Manage Roles and Permissions](cloud-canvas-rm-security-lmbr-aws.md).

### Syntax

```
lmbr_aws {command} {command-arguments}
```

*{command}* is one of the commands listed in the command summary section below. *{command-arguments}* are whatever arguments that command takes. Arguments shared by most commands appear in the [Common Arguments](#cloud-canvas-command-line-common-arguments) section. Arguments specific to a single command appear in that command's own detail section.

### Configuration

The tool pulls its default AWS configuration from the very same `~/.aws/credentials` and `~/.aws/config` files the AWS command line tools use (for information, see [Configuring the AWS Command Line Interface]). Note that `lmbr_aws` works even without the AWS command line interface installed.

### Environment Variables

As with the AWS command line tools, you can override the default AWS configuration through these environment variables.
+ `AWS_ACCESS_KEY_ID` The access key for your AWS account.
+ `AWS_SECRET_ACCESS_KEY` The secret key for your AWS account.
+ `AWS_DEFAULT_REGION` The default region to use; for example, `us-east-2`.
+ `AWS_PROFILE` The default credential and configuration profile to use, if any.

### Configuration Arguments

The arguments below let you override the AWS configuration coming from every other source:
+ `--assume-role{role-name}` or `-R {role-name}` – Names the IAM role to assume when carrying out the requested actions. The credentials in `~/.aws/credentials` must be permitted to assume that role.
+ `--aws-access-key {access-key}` – The AWS access key to use.
+ `--aws-secret-key {secret-key}` – The AWS secret key to use.
+ `--profile {profile-name}` or `-P {profile-name}` – The AWS command line tool profile to use.

### Common Arguments

On top of their own arguments, most `lmbr_aws` commands accept the following:
+ `--aws-directory {aws}` – Names the `{game}\AWS` directory to use. It defaults to the value of the `sys_game_folder` property from `{root}\bootstrap.cfg` with `AWS` tacked on.
+ `--game-directory {directory}` – Where the game project directory lives. Defaults to `{root}\{game}`, where *{game}* comes from the `sys_game_folder` setting in `{root}\bootstrap.cfg`.
+ `--help` or `-h` – Show the command's help.
+ `--no-prompt` – Suppresses any calls that would ask for input at the command prompt window.
+ `--region-override {AWS_region}` – Name a non-default AWS region to use in your `local-project-settings.json` file.

`--root-directory {root}` – Names the *lumberyard_installation*`\dev` directory. Defaults to the current working directory.
+ `--user-directory {user}` – Where the user cache directory lives. Defaults to `{root}\Cache\{game}\AWS`, where *{game}* comes from the `sys_game_folder` setting in `{root}\bootstrap.cfg`.
+ `--verbose` – Print extra output while commands run.

### Commands

What follows are the `lmbr_aws` commands.

### `cleanup` Command

The `lmbr_aws --cleanup` command removes resources you no longer want from your AWS account.

**Warning**
Keep these points in mind before running the cleanup tool:
Steer clear of the cleanup tool if your project stack name starts with an IAM user name you'd rather keep. Running it anyway can wipe out that IAM user along with its roles and profiles.
Deleting an AWS resource permanently destroys whatever objects are kept in it. Delete an S3 bucket, for instance, and every object inside it goes too.

#### --cleanup

Unlike the other lmbr_aws commands, the cleanup command opens the way a command argument does, with a leading two '--'. In the example below, swap *{cleanup-command-parameters}* for any of the valid cleanup arguments shown in the list that follows.

```
lmbr_aws --cleanup {cleanup-command-parameters}
```

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `cleanup` command takes these arguments:
+ `--aws-access-key {aws-access-key}`

The AWS access key to use.
+ `--aws-secret-key {aws-secret-key}`

The AWS secret key to use.
+ `--delete-global-resources`

Optional. When the `--region` argument is given, removes global resources like IAM roles and Amazon S3 buckets. Disregarded if `--region` is left out.
+ `--confirm-deletion`

Optional. Paired with `--delete-global-resources` to confirm you grasp that AWS resources will be removed. Handy for automation.
+ `--prefix {prefix [prefix...]}`

Optional. Removes stacks and Amazon S3 buckets in AWS bearing the prefixes you specify.
+ `--except {exception [exception...]}`

Optional. Spares resources whose names start with the exceptions you give. Useful, say, for clearing out old results while a test is still running.
+ `--profile {profile}`

Optional. The AWS profile to use. Falls back to the default AWS profile. AWS access and secret keys win out over the profile when they're set.
+ `--region {region}`

Optional. The AWS region to use. Falls back to `us-east-1`.

For more on the cleanup tool, see [Freeing Up AWS Resources](cloud-canvas-administration-aws-resource-cleanup.md).

### `cloud-gem` Commands

The `lmbr_aws cloud-gem` commands create, enable, and disable cloud gems.

#### cloud-gem create

Create a cloud gem. New as of Lumberyard 1.11.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `cloud-gem create` command takes these arguments:
+ `--directory {path}`

Optional. Where the gem gets created. Defaults to `\dev\Gems\{name}\v{N}`, where *{name}* is whatever the `--gem` option specified and *{N}* is the major part of the gem version number as set by the `--version` option.
+ `--enable`

Optional. Switch the gem on for the current project as it's created. By default a newly created gem stays off.
+ `--gem {name}`

Required. The name of the gem to create.
+ `--initial-content {initial-content-type}`

Optional. Seed the cloud gem's `AWS` directory with the contents named by `{initial-content-type}`.

The possible values for `{initial-content-type}` are below.
**Note**
Before the `api` content options will work, do one of these:
Within Lumberyard Setup Assistant, choose **Compile the game code**
From a command prompt window in the `\dev\Tools\LmbrSetup\Win` directory, run the command below:

```
    lmbr capabilities enable compilegame
    ```
  + `api-lambda`

Sets up a resource group with Amazon API Gateway and AWS Lambda function resources that follow the Cloud Gem Framework's Service API pattern. You're free to add more AWS resources later.
  + `api-lambda-bucket`

Sets up a resource group with API Gateway and Lambda function resources that follow the Cloud Gem Framework's Service API pattern. Also adds an Amazon S3 bucket resource.
  + `api-lambda-dynamodb`

Sets up a resource group with API Gateway and Lambda function resources that follow the Cloud Gem Framework's Service API pattern. Also adds an Amazon DynamoDB table resource.
  + `bucket`

Sets up a resource group holding an Amazon S3 bucket resource.
  + `lambda`

Sets up a resource group holding a Lambda function resource.
  + `no-resources`

Sets up a resource group holding no resources (apart from [AccessControl](cloud-canvas-setting-access-permissions.md#cloud-canvas-setting-access-permissions-access-control), which is mandatory). This is the default.
  + `resource-manager-plugin`

Sets up a resource manager plugin.
+ `--no-cpp-code`

Optional. Sets up a gem carrying no C++ code that doesn't build into a `.dll` file. Such a gem may still hold resource group definitions and/or resource manager plugins.
+  `--version {version}`

Optional. Pin the gem version to the number given by `{version}`. Defaults to `1.0.0`. The version number has to follow the `{number}.{number}.{number}` format.

#### cloud-gem disable

Switch off a cloud gem that's in the current project. New as of Lumberyard 1.11.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `cloud-gem disable` command takes these arguments:
+ `--gem {name}`

Required. The name of the gem to disable.

#### cloud-gem enable

Switch on a cloud gem that's in the current project. New as of Lumberyard 1.11.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `cloud-gem enable` command takes these arguments:
+ `--gem {name}`

Required. The name of the gem to enable.

### `deployment` Commands

The `lmbr_aws deployment` commands handle Cloud Canvas deployments.

**Note**
From Lumberyard 1.16 onward, the `deployment` commands install, change, or remove gems one after another rather than all at once. That sidesteps problems that crop up in AWS when several resource groups are created, updated, or deleted simultaneously.
You can override this default with the `--parallel` option, as shown in the examples below:

```
lmbr_aws deployment create --deployment deployment_name --parallel
lmbr_aws deployment update --parallel
lmbr_aws deployment delete --deployment deployment_name --parallel
```

**Warning**
Because it sharply raises the chance of errors when you change your deployment, the `--parallel` option is discouraged.

#### deployment create

Build a full, self-standing copy of every resource the Lumberyard project requires.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `deployment create` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Required. The name of the deployment to create.
+ `--confirm-aws-usage` or `-C`

Optional. Acknowledges that `deployment create` will create AWS resources you might be billed for and may take actions that affect permissions in your AWS account. Supply this argument to turn off the related confirmation prompt.

#### deployment default

Set or display the default user and project deployments.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `deployment default` command takes these arguments:
+ `--set {deployment}`

Optional. Points the default at the deployment name you provide.
+ `--clear`

Optional. Clears the defaults.
+ `--show`

Optional. Displays the defaults.
+ `--project`

Optional. Applies `--set` and `--clear` to the project default rather than the user default. Disregarded for `--show`.

You may use only one of `--set`, `--clear`, and `--show` at a time.

When `--set` or `--clear` is given, the command rewrites the `{root}\user\AWS\user-settings.json` file. With `--project` supplied, the `{root}\{game}\AWS\project-settings.json` file is rewritten instead.

#### deployment delete

Remove a full, self-standing copy of every resource the Lumberyard project requires.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `deployment delete` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Required. The name of the deployment to delete.
+ `--confirm-resource-deletion`

Optional. Acknowledges that the command will permanently remove the resources for the named deployment. Leave it off and you'll get a confirmation prompt.

**Note**
AWS CloudFormation can't delete stacks defining Amazon S3 buckets that still hold data. So that project stacks can be deleted, the `project-template.json` file gives the configuration bucket a `DeletionPolicy` of `Retain`. That keeps AWS CloudFormation from deleting the bucket when the project stack goes. Once the project stack is gone, the command empties the configuration bucket of all objects and then deletes the bucket.

#### deployment list

List every deployment in the local project.

Example output:

```
Name               Status           Reason                                                                        Timestamp          Id
-----------------  ---------------  ----------------------------------------------------------------------------  -----------------  --------------------------------------------------------------------------------------------------------------------------
AnotherDeployment  CREATE_PENDING   Resource is defined in the local project template but does not exist in AWS.
Development        CREATE_COMPLETE                                                                                03/04/16 18:43:11  arn:aws:cloudformation:us-east-2:<ACCOUNTID>:stack/foo-hw-Development-ZDLXUB7FKR94/8e6492f0-e248-11e5-8e7e-50d5ca6e60ae

User Default Deployment:    (none)
Project Default Deployment: Development
Release Deployment:         (none)
```

#### deployment list-resources

List all the resources tied to the project.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `deployment list-resources` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. The name of the deployment whose resources to list. Left off, it lists every resource in the project.

#### deployment protect

Flags a deployment as protected and warns whenever a user (say, a game developer, programmer, or tester) tries to point a development game client at live resources. For more information, see [Using Protected Deployments ](cloud-canvas-protected-deployments.md).

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `deployment protect` command takes these arguments:
+ `--set {deployment-name}`

Optional. Marks the deployment as protected.
+ `--clear {deployment-name}`

Optional. Marks the deployment as not protected.
+ `--show`

Optional. Lists which deployments are protected right now.
**Note**
To see the protected status of deployments, you can also turn to either the [deployment list](#cloud-canvas-command-line-deployment-list) or [mappings list](#cloud-canvas-command-line-mappings-list) command.

#### deployment release

Sets, displays, or removes the release deployment.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `deployment release` command takes these arguments:
+ `--set {deployment-name}`

Required. The name of the deployment to mark as the release.
+ `--clear`

Strips the release designation from whichever deployment currently holds it.
+ `--show`

Displays the deployment currently set as the release deployment.

#### deployment tags

Handles a deployment's tags. Deployment tags name resource group overrides for a deployment.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `deployment tags` command takes these arguments:
+ `--add` *{tag}* [*{tag}* ...]

Optional. Names the tags to add to a deployment. They're stored in the `lumberyard_version\dev\project_name\AWS\local-project-settings.json` file.
+ `--clear`

Optional. Wipes every tag from a deployment.
+ `--delete` *{tag}* [*{tag}* ...]

Optional. Names the tags to remove from a deployment.
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. The deployment's name.
+ `--list`

Optional. Lists all of a deployment's tags.

#### deployment update-access

Sets, displays, or removes the release deployment.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `deployment update-access` command takes these arguments:
+ `--confirm-aws-usage` or `-C`

Optional. Acknowledges that this command creates AWS resources you might be billed for and may take actions that affect permissions in your AWS account. Supply this argument to turn off the related confirmation prompt.
+ `--confirm-resource-deletion`

Optional. When the operation will delete resources for good, confirms your acknowledgement and approval. Leave it off and you'll be asked to confirm before the operation completes. Supply this argument to turn off the related confirmation prompt.
+ `--confirm-security-change`

Optional. Acknowledges that this command may make security-related changes. Supply this argument to turn off the related confirmation prompt.
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. The name of the deployment whose access stack gets updated. Left off, the default deployment is updated. Use * to update every deployment.

#### deployment update, deployment upload, deployment upload-resources

Updates a deployment. You can run `deployment upload` or `deployment upload-resources` in place of `deployment update`.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `deployment update` command takes these arguments:
+ `--confirm-aws-usage` or `-C`

Optional. Acknowledges that this command creates AWS resources you might be billed for and may take actions that affect permissions in your AWS account. Supply this argument to turn off the related confirmation prompt.
+ `--confirm-resource-deletion`

Optional. When the operation will delete resources for good, confirms your acknowledgement and approval. Leave it off and you'll be asked to confirm before the operation completes. Supply this argument to turn off the related confirmation prompt.
+ `--confirm-security-change`

Optional. Acknowledges that this command may make security-related changes. Supply this argument to turn off the related confirmation prompt.
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. The name of the deployment to update. Left off, the default deployment is updated.

### `function` Commands

The `lmbr_aws function` commands handle folders, CloudWatch logs, and code for Lambda functions.

#### function create-folder

Rebuilds the default function folder for a Lambda function resource.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `function create-folder` command takes these arguments:
+ `--function {function-name}` or `-f {function-name}`

Required. The logical name of a Lambda function resource.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. A resource group's name.
+ `--force`

Optional. Bypasses the checks for whether the resource exists and what type it is. Use it when building folders for functions not yet created.

#### function get-log

Pulls data out of a CloudWatch Logs log file.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `function get-log` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. A deployment's name. Give this and you must also give `--resource-group`. Leave it off and the function has to exist in the project stack.
+ `--function {function-name}` or `-f {function-name}`

Required. The logical name of a Lambda function resource.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Optional. A resource group's name. Give this and you must also give `--deployment`.
+ `--log-stream-name {log-stream-name}` or `-l {log-stream-name}`

Optional. A full or partial log stream name. Left off, the newest log stream is shown.

#### function upload-code

Refreshes Lambda functions for a deployment or project.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `function upload-code` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. The name of a deployment to update. Give neither this nor `--project` and the default deployment is updated. Give `--project` and `--deployment` is ignored.
+ `--function {function-name}`

Optional. The name of the Lambda function to update. Left off, every Lambda function in the resource group is updated.
+ `--keep`

Optional. Hold onto the generated `.zip` file rather than deleting it once it's uploaded.
+ `--project`

Optional. Updates the project. Takes precedence over `--deployment`.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Optional. The name of a resource group holding the function to update.

### `login-provider` Commands

The `lmbr_aws login-provider` commands add, remove, and update social network login providers within the Amazon Cognito identity pool configuration.

#### login-provider add

Add a player login provider into the Amazon Cognito identity pool configuration. Login providers let your game's players sign in with their social network identity, such as Facebook, or with their Amazon identity. For more information, see [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `login-provider add` command takes these arguments:
+ `--provider {provider-name}`

Required. The provider's name. It has to be `amazon`, `google` or `facebook`, or, for a generic OpenID provider, a name of your choosing.
+ `--app-id {application-id}`

Required. The application id from your login provider (usually distinct from your client ID).
+ `--client-id {client-id}`

Required. The unique application client ID for the login provider.
+ `--client-secret {client-secret}`

Required. The secret key to use with your login provider.
+ `--redirect-uri {redirect-uri}`
