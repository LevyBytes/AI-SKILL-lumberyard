# Resource Definitions, Resource Deployments

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Resource Definitions; Resource Deployments.

## Resource Definitions

### Resource Definitions

Your game project's resource definitions are AWS CloudFormation template files that lay out the resources (DynamoDB databases, Lambda functions, and access control information, for example) AWS will create for the game. Game code uses AWS resources and counts on them existing and being set up a certain way. The resource definitions are what fix that architecture and configuration.

### Game Resource Definitions

The game's required resources are described in files beneath the `dev\{game}\AWS` directory, where `dev` is the Lumberyard installation's `\dev` subdirectory and *{game}* is the directory named by the `sys_game_folder` property in the \`dev\bootstrap.cfg` file. If your game is the Samples Project, for instance, your resource definition path might be `C:\lumberyard_version\dev\SamplesProject\AWS`. Check these files into the project's source control alongside the rest of your game code and data.

The `lmbr_aws` [project create](cloud-canvas-command-line.md#cloud-canvas-command-line-project-create) command is what generates the default *{game}*`\AWS` directory contents.

On top of that, some user-specific configuration data lives in the `dev\Cache\{game}\{OS}\user\AWS` directory. Keep that directory's contents out of the project's source control.

What follows is the layout of these `AWS` directories.

```
dev\{game}\AWS\
    resource-group\
        {resource-group-name}\
            lambda-function-code\
                (Lambda function Code)
            resource-template.json
    local-project-settings.json

dev\Cache\{game}\{OS}\user\AWS\
    user-settings.json
```

The sections below cover the `.json` files.

### resource-group\*{resource-group}* Directory

The game's AWS resources are split into distinct resource groups. The `resource-group` directory holds each of them in its own `{resource-group}` subdirectory. A `{resource-group}` subdirectory usually carries your game project's name and may hold a `lambda-function-code` directory and a `resource-template.json` file.

#### The lambda-function-code Directory

The `lambda-function-code` subdirectory shows up when a resource template declares [Lambda function] resources. It can carry the source files that implement those functions. When it uses the template to update the AWS CloudFormation stack, Lumberyard uploads the code from this directory.

**Note**
Using the `lambda-function-code` directory is deprecated. For details, see [Lambda Code Directories](#cloud-canvas-resource-definitions-lambda-code-directory).

#### resource-template.json

A `resource-template.json` file is an [AWS CloudFormation template] declaring the AWS resources tied to each resource group. Any AWS resource type AWS CloudFormation supports can go in your `resource-template.json` file. The available resource types are listed in the AWS CloudFormation [AWS Resource Types Reference].

To work out which resource group stacks belong in a deployment, Lumberyard scans the `resource-template.json` files in `AWS\resource-group` subdirectories and in the `AWS` subdirectories of enabled cloud gems. Two examples follow.

```
\dev\CloudGemSamples\AWS\resource-group\CloudGemAWSBehavior\resource-template.json
\dev\Gems\CloudGemMessageOfTheDay\AWS\resource-template.json
```

#### **local-project-settings.json**

The `dev\<project name>\AWS\local-project-settings.json` file holds a `ProjectStackId` identifier pointing into AWS, the Cloud Gem Framework version number, and a list of any resource groups disabled for the project. The example below shows the shape of the `local-project-settings.json` file for the Cloud Gem Samples project:

```
{
    "ProjectStackId": "arn:aws:cloudformation:{aws-region}:{aws-access-id}:stack/CloudGemSamples/{uuid}",
    "DisabledResourceGroups": [],
    "FrameworkVersion": "1.1.1"
}
```

**Note**
Before Lumberyard 1.11, the `local-project-settings.json` file tracked which resource groups were *enabled*. Since every resource group of a cloud gem turns on when the gem is enabled, recording just the disabled ones makes them easier to pick out for debugging. See [resource-group disable](cloud-canvas-command-line.md#cloud-canvas-command-line-resource-group-disable).

**Note**
As of Lumberyard 1.8, the `project-settings.json` file lives in the project's [Configuration Bucket](cloud-canvas-resource-deployments.md#cloud-canvas-configuration-bucket). The project's AWS CloudFormation stack template defines that bucket.

##### ProjectStackId Property

The `ProjectStackId` property points to the [AWS CloudFormation stack] for the project. That stack carries the resources Cloud Canvas uses to manage your Lumberyard project. At first, the `ProjectStackId` property is absent from the `local-project-settings.json` file. Once the project stack is created, the `ProjectStackId` property gets written into the file and equals the project's AWS CloudFormation stack ID.

The [project create](cloud-canvas-command-line.md#cloud-canvas-command-line-project-create) command sets the `ProjectStackId` property. If for whatever reason you'd rather tie the project to a project stack that already exists, the AWS Management Console lets you retrieve that stack's ARN for pasting into the `local-project-settings.json` file: in the console, open AWS CloudFormation, pick the stack, choose **Overview**, then copy what the `Stack Id` property holds.

#### user-settings.json

The `user-settings.json` file carries user-specific configuration data. It gets created the first time the Cloud Canvas Resource Manager runs, or the first time `lmbr_aws` runs against a project.

**File Location**
You'll find the `user-settings.json` file at `dev\Cache\{game}\{OS}\user\AWS\user-settings.json`. It sits apart from the `dev\{game}\AWS` directory that holds the other files in this section because it shouldn't go into the project's source control.

**Default AWS Profile**
The `DefaultProfile` section of the `user-settings.json` file holds the AWS profile the `lmbr_aws` command uses for the project. To set the profile for a Cloud Canvas project, run this command:

```
lmbr_aws profile default --set profile_name
```

For details, see [profile default](cloud-canvas-command-line.md#cloud-canvas-command-line-profile-default).

### Project Template Files

Cloud Canvas project template files are [AWS CloudFormation templates] that declare a project's resources, stacks, and deployment permissions. The project template files are these:
+ `project-template.json`
+ `deployment-template.json`
+ `deployment-access-template.json`

Each of these template files can be rounded out by a matching `*-extensions.json` file. Beginning with Lumberyard 1.10, these files sit in the `\Gems\CloudGemFramework\vN\ResourceManager\resource_manager\templates` directory, where *N* stands for a Cloud Gem framework version number.

### project-template.json

The `project-template.json` file is an [AWS CloudFormation template] declaring project-wide resources that prop up the Cloud Canvas resource management system. On Cloud Canvas Resource Manager, see [Understanding Cloud Canvas Resource Manager](cloud-canvas-ui-rm-overview.md). On security matters, see [Understanding the Resource Manager Security System](cloud-canvas-rm-security.md).

### deployment-template.json

In Lumberyard versions before 1.10, each of the project's resource groups had its stack defined within the project's copy of the `deployment-template.json` file. Those resources now get folded into the base template before it heads to AWS CloudFormation. To settle which resource group stacks to include, Lumberyard scans the `resource-template.json` files in `AWS\resource-group` subdirectories and in the `AWS` subdirectories of enabled gems.

### deployment-access-template.json

The `deployment-access-template.json` file is an [AWS CloudFormation Template] declaring the resources that secure a deployment. On Cloud Canvas Resource Manager, see [Understanding Cloud Canvas Resource Manager](cloud-canvas-ui-rm-overview.md). On security matters, see [Understanding the Resource Manager Security System](cloud-canvas-rm-security.md).

#### Parameters

The deployment access stack declares parameters that pin down the deployment and the other resources needed to stand up security for it. Cloud Canvas supplies a value for each of these parameters when a deployment is created.

#### Resources

This section runs through a few of the key resources declared in the example `deployment-access-template.json` file.

##### Player

The `Player` resource lays out the [IAM role] that fixes the access handed to the player. For the game to invoke a Lambda function, for instance, the player needs the `lambda:InvokeFunction` action allowed on that Lambda function resource.

What shapes the role's policies are the `PlayerAccess` metadata elements sitting on resources in the project's resource templates (see [resource-template.json](#cloud-canvas-resource-template)). The `PlayerAccess` custom resources appearing in the [deployment-access-template.json](#cloud-canvas-deployment-access-template) and the [resource-template.json](#cloud-canvas-resource-template) files keep those policies current. The `PlayerAccessIdentityPool` [Amazon Cognito identity pool] resource is what lets players take on this role.

For details, see [PlayerAccessIdentityPool](#cloud-canvas-deployment-access-template-player-access-identity-pool-resource) and [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

##### PlayerLoginRole

The `PlayerLoginRole` resource lays out the [IAM role] the player briefly takes on as part of logging in.

For details, see [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

##### PlayerLoginIdentityPool

The `PlayerLoginIdentityPool` resource lays out the [Amazon Cognito identity pool] that hands the player a temporary identity while logging in.

For details, see [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

##### PlayerAccessIdentityPool

The `PlayerAccessIdentityPool` resource lays out the [Amazon Cognito identity pool] that grants the player a short-lived identity throughout sign-in.

For details, see [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

### Template Extension Files

Beginning with Lumberyard 1.10, the extension files below let you add resources to the project templates:
+ `deployment-access-template-extensions.json`
+ `deployment-template-extensions.json`
+ `project-template-extensions.json`

The extension files let you declare new outputs, metadata, and resources. Adding template parameters isn't supported.

To build extension files, lean on the `lmbr_aws` [project create-extension-template](cloud-canvas-command-line.md#cloud-canvas-command-line-project-create-extension-template) command. To produce a template file of a given type, pass the matching argument, as the examples below show.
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

Where code directories live and how they're named changed in Lumberyard 1.10. For details, see [Cloud Gem Framework and Resource Manager Versioning](cloud-canvas-cgf-rm-versioning.md).

### Lambda Code Directories

Beginning with Lumberyard 1.10, we suggest putting your Lambda code in `AWS\lambda-code\<lambda-name>` directories (for example, `dev\Gems\CloudGemPlayerAccount\AWS\lambda-code`) and your shared code in a `common-code` directory (for example, `dev\Gems\CloudGemPlayerAccount\AWS\common-code`).

In Lumberyard versions before 1.10, the code for a resource group's Lambda functions sat in an `AWS\lambda-function-code` directory. As of Lumberyard 1.10, leaning on `AWS\lambda-function-code` and `AWS\<lambda-name>-lambda-code` directories is no longer advised. A future release will drop support for them. Put your Lambda code in `AWS\lambda-code\<lambda-name>` directories instead.

The `shared-lambda-code` directory is likewise no longer advised. Support for it will be dropped in a future release as well. Reach for the more flexible `common-code` directory instead. For details, see [Using Shared Code](cloud-canvas-cgf-shared-code.md). For how to bring your projects and cloud gems up to version 1.0.0 of the Cloud Gem framework, see [Updating Projects and Cloud Gems to Version 1.0.0 of the Cloud Gem Framework](cloud-canvas-cgf-updating-projects-gems.md).

### The project-code Directory

The `dev\Gems\CloudGemFramework\vN\AWS\project-code` subdirectory holds the source for the [AWS CloudFormation Custom Resource] handler used in the project's AWS CloudFormation templates. For background on custom resources, see [Custom Resources](cloud-canvas-custom-resources.md).

It also holds the code that runs the token-exchange stage when a player signs in. For details, see [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

## Resource Deployments

### Resource Deployments

You realize deployments with [AWS CloudFormation stacks], creating and managing those stacks through the tools Lumberyard supplies.

A project can declare as many deployments as it likes, up to whatever ceilings AWS CloudFormation imposes (for details, see [AWS CloudFormation Limits]). Each deployment carries its own fully independent set of the resources the game needs. You might, for example, keep separate development, test, and release deployments so your development and test teams can work apart from the deployment serving the released game.

An AWS account hosting a Lumberyard project carries these resources:
+ *{project}* – An AWS CloudFormation stack serving as the container for all of the project's deployments.
+ *{project}*-`Configuration` – An S3 bucket where configuration data is kept.
+ *{project}*-`ProjectResourceHandler` – A Lambda function implementing the handler for the custom resources the templates use. See [Custom Resources](cloud-canvas-custom-resources.md).
+ *{project}*-`ProjectResourceHandlerExecution` – An IAM role granting the permissions the `ProjectResourceHandler` Lambda function uses while running.
+ *{project}*-`PlayerAccessTokenExchange` – A Lambda function that carries out the token-exchange stage as a player signs in. For details, see [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).
+ *{project}*-`PlayerAccessTokenExchangeExecution`– An IAM role granting the permissions the `PlayerAccessTokenExchange` Lambda function uses while running.
+ *{project}*-*{deployment}* – AWS CloudFormation stacks for each of the project's deployments.
+ *{project}*-*{deployment}*`Access` – AWS CloudFormation stacks governing access to each of the project's deployments.
+  *{project}*-*{deployment}*`Access-PlayerAccessIdentityPool` – An Amazon Cognito identity pool used for player identity. For details, see [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).
+  *{project}*-*{deployment}*`Access-PlayerLoginIdentityPool` – An Amazon Cognito identity pool that issues the short-lived player identity relied on while a player signs in. For details, see [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).
+ *{project}*-*{deployment}*-*{resource-group}* – An AWS CloudFormation stack for each resource group of the project.
+ *{project}*-*{deployment}*-*{resource-group}*-*{resource}* – The resources a resource group declares. Because of the way AWS CloudFormation operates, unique identifiers get appended to parts of these names. For a project named MyGame with a deployment named Development and a feature named HighScore, for instance, a Scores resource would actually be named something like: `MyGame-Development-1FLFSUKM3MC4B-HighScore-1T7DK9P46SQF8-Scores-1A1WIH6MZKPRI`. Under most conditions the tools Lumberyard provides keep these real resource names out of sight.
+  *{project}*-*{iam-policy-or-role}* – An IAM policy or role managing resource and deployment permissions. For details, see [Cloud Canvas Built-In Roles and Policies](cloud-canvas-built-in-roles-and-policies.md).

### Configuration Bucket

The configuration [Amazon S3 bucket] holds the project's configuration data. It sits at `/s3/buckets/<projectname>-configuration-<ID>/`. Uploads to this bucket are handled by the tools that ship with Cloud Canvas.

The `cgp-resource-code` directory carries resource and deployment information for cloud gems in the Cloud Gem Portal. The `upload` directory carries objects that the Cloud Canvas tools push up from the `{game}/AWS` directory whenever stack management operations run. Each operation's uploads get a unique *{upload-id}* value so concurrent operations don't tread on one another.

### **project-settings.json**

The `project-settings.json` file holds project configuration data.

The `project-settings.json` file is laid out like this:

```
{
    "{key}": "{value}",
    "deployment": {
        "{deployment}": {
            "{key}": "{value}",
            "resource-group": {
                "{resource-group}": {
                   "{key}": "{value}"
                }
            }
        }
    }
}
```

Each *{key}* and *{value}* pair stands for an individual setting. Pairs at the root apply to the project. Pairs under *{deployment}* apply to that deployment. Pairs under *{resource-group}* apply to that resource group. Either or both of *{deployment}* and *{resource-group}* may be `*` to signal that the settings they hold apply to every deployment or resource group. Settings beneath a named entry win out over settings beneath a `*` entry.

**Note**
As of Lumberyard 1.8, the `ProjectStackId` property lives in the `dev\<project name>\AWS\local-project-settings.json` file. For details, see [ProjectStackId Property](cloud-canvas-resource-definitions.md#cloud-canvas-local-project-settings-stackid-property).

#### DefaultDeployment Property

The `DefaultDeployment` property names the deployment used by default while working in Lumberyard Editor. The `DefaultDeployment` property in the [user-settings.json](cloud-canvas-resource-definitions.md#cloud-canvas-user-settings) file takes precedence over this one. You can set the project and user defaults with the `lmbr_aws` [deployment default](cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-default) command. The `lmbr_aws` [mappings update](cloud-canvas-command-line.md#cloud-canvas-command-line-mappings-update) command also draws on the `DefaultDeployment` setting.

#### ReleaseDeployment Property

The `ReleaseDeployment` property names the deployment meant for release builds of the game. The `lmbr_aws` [mappings update](cloud-canvas-command-line.md#cloud-canvas-command-line-mappings-update) command draws on the `ReleaseDeployment` setting.

#### DeploymentStackId Property, PendingDeploymentStackId

The `DeploymentStackId` property points to the [AWS CloudFormation stack] for a deployment. The `PendingDeploymentStackId` property points to a stack whose deployment hasn't completed yet. Under these stacks sit the project's resource groups as child resources. For details, see [Resource Deployments](#cloud-canvas-resource-deployments).

The [deployment create](cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-create) command sets the `DeploymentStackId` property. If for whatever reason you'd rather tie the deployment to one that already exists, grab the relevant ARN from the AWS Management Console and drop it into the `project-settings.json` file: in the console, open AWS CloudFormation, pick the stack, choose **Overview**, then copy what the `Stack Id` property holds.

#### DeploymentAccessStackId Property

The `DeploymentAccessStackId` property points to the AWS CloudFormation stack for the resources that govern access to a deployment.

The [deployment create](cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-create) command sets the `DeploymentAccessStackId`. If for whatever reason you'd rather tie the deployment to a deployment stack that already exists, fetch its ARN through the AWS Management Console and write it into the `project-settings.json` file: in the console, open AWS CloudFormation, pick the stack, choose **Overview**, then copy what the `Stack Id` property holds.

#### parameter Property

The `parameter` property supplies the values for resource template parameters. It has to take the form below.

```
{
    ...
                    "parameter": {
                        "{template-parameter-name-1}": {template-parameter-value-1},
                        ...
                        "{template-parameter-name-n}": {template-parameter-value-n}
                    }
    ...
}
```
