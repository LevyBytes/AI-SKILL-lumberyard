# Resource Definitions

<a id="source-resource-definitions-resource-deployments"></a> <a id="source-overview"></a> <a id="source-resource-definitions"></a> <a id="source-resource-definitions-1"></a> <a id="source-game-resource-definitions"></a> <a id="source-resource-groupresource-group-directory"></a> <a id="source-the-lambda-function-code-directory"></a> <a id="source-resource-templatejson"></a> <a id="source-local-project-settingsjson"></a>

Your game project's resource definitions are AWS CloudFormation template files that lay out the resources (DynamoDB databases, Lambda functions, and access control information, for example) AWS will create for the game. Game code uses AWS resources and counts on them existing and being set up a certain way. The resource definitions are what fix that architecture and configuration.

### Game Resource Definitions

The game's required resources are described in files beneath the `dev\{game}\AWS` directory, where `dev` is the Lumberyard installation's `\dev` subdirectory and *{game}* is the directory named by the `sys_game_folder` property in the \`dev\bootstrap.cfg` file. If your game is the Samples Project, for instance, your resource definition path might be `C:\lumberyard_version\dev\SamplesProject\AWS`. Check these files into the project's source control alongside the rest of your game code and data.

The `lmbr_aws` [project create](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-project-create) command is what generates the default *{game}*`\AWS` directory contents.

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
Using the `lambda-function-code` directory is deprecated. For details, see [Lambda Code Directories](template-extension-files.md).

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
Before Lumberyard 1.11, the `local-project-settings.json` file tracked which resource groups were *enabled*. Since every resource group of a cloud gem turns on when the gem is enabled, recording just the disabled ones makes them easier to pick out for debugging. See [resource-group disable](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-resource-group-disable).

**Note**
As of Lumberyard 1.8, the `project-settings.json` file lives in the project's [Configuration Bucket](../resource-deployments/configuration-bucket.md). The project's AWS CloudFormation stack template defines that bucket.
