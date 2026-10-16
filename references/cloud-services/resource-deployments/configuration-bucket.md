# Resource Deployments

<a id="source-resource-deployments"></a> <a id="source-resource-deployments-1"></a> <a id="source-configuration-bucket"></a> <a id="source-project-settingsjson"></a> <a id="source-defaultdeployment-property"></a> <a id="source-releasedeployment-property"></a> <a id="source-deploymentstackid-property-pendingdeploymentstackid"></a> <a id="source-deploymentaccessstackid-property"></a>

You realize deployments with [AWS CloudFormation stacks], creating and managing those stacks through the tools Lumberyard supplies.

A project can declare as many deployments as it likes, up to whatever ceilings AWS CloudFormation imposes (for details, see [AWS CloudFormation Limits]). Each deployment carries its own fully independent set of the resources the game needs. You might, for example, keep separate development, test, and release deployments so your development and test teams can work apart from the deployment serving the released game.

An AWS account hosting a Lumberyard project carries these resources:
+ *{project}* – An AWS CloudFormation stack serving as the container for all of the project's deployments.
+ *{project}*-`Configuration` – An S3 bucket where configuration data is kept.
+ *{project}*-`ProjectResourceHandler` – A Lambda function implementing the handler for the custom resources the templates use. See [Custom Resources](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-custom-resources.md).
+ *{project}*-`ProjectResourceHandlerExecution` – An IAM role granting the permissions the `ProjectResourceHandler` Lambda function uses while running.
+ *{project}*-`PlayerAccessTokenExchange` – A Lambda function that carries out the token-exchange stage as a player signs in. For details, see [Controlling Access to Resources](../controlling-access-to-resources.md).
+ *{project}*-`PlayerAccessTokenExchangeExecution`– An IAM role granting the permissions the `PlayerAccessTokenExchange` Lambda function uses while running.
+ *{project}*-*{deployment}* – AWS CloudFormation stacks for each of the project's deployments.
+ *{project}*-*{deployment}*`Access` – AWS CloudFormation stacks governing access to each of the project's deployments.
+  *{project}*-*{deployment}*`Access-PlayerAccessIdentityPool` – An Amazon Cognito identity pool used for player identity. For details, see [Controlling Access to Resources](../controlling-access-to-resources.md).
+  *{project}*-*{deployment}*`Access-PlayerLoginIdentityPool` – An Amazon Cognito identity pool that issues the short-lived player identity relied on while a player signs in. For details, see [Controlling Access to Resources](../controlling-access-to-resources.md).
+ *{project}*-*{deployment}*-*{resource-group}* – An AWS CloudFormation stack for each resource group of the project.
+ *{project}*-*{deployment}*-*{resource-group}*-*{resource}* – The resources a resource group declares. Because of the way AWS CloudFormation operates, unique identifiers get appended to parts of these names. For a project named MyGame with a deployment named Development and a feature named HighScore, for instance, a Scores resource would actually be named something like: `MyGame-Development-1FLFSUKM3MC4B-HighScore-1T7DK9P46SQF8-Scores-1A1WIH6MZKPRI`. Under most conditions the tools Lumberyard provides keep these real resource names out of sight.
+  *{project}*-*{iam-policy-or-role}* – An IAM policy or role managing resource and deployment permissions. For details, see [Cloud Canvas Built-In Roles and Policies](../cloud-canvas-built-in-roles-and-policies/built-in-roles.md).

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
As of Lumberyard 1.8, the `ProjectStackId` property lives in the `dev\<project name>\AWS\local-project-settings.json` file. For details, see [ProjectStackId Property](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-local-project-settings-stackid-property).

#### DefaultDeployment Property

The `DefaultDeployment` property names the deployment used by default while working in Lumberyard Editor. The `DefaultDeployment` property in the [user-settings.json](../working-with-json-files.md) file takes precedence over this one. You can set the project and user defaults with the `lmbr_aws` [deployment default](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-default) command. The `lmbr_aws` [mappings update](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-mappings-update) command also draws on the `DefaultDeployment` setting.

#### ReleaseDeployment Property

The `ReleaseDeployment` property names the deployment meant for release builds of the game. The `lmbr_aws` [mappings update](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-mappings-update) command draws on the `ReleaseDeployment` setting.

#### DeploymentStackId Property, PendingDeploymentStackId

The `DeploymentStackId` property points to the [AWS CloudFormation stack] for a deployment. The `PendingDeploymentStackId` property points to a stack whose deployment hasn't completed yet. Under these stacks sit the project's resource groups as child resources. For details, see [Resource Deployments](configuration-bucket.md).

The [deployment create](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-create) command sets the `DeploymentStackId` property. If for whatever reason you'd rather tie the deployment to one that already exists, grab the relevant ARN from the AWS Management Console and drop it into the `project-settings.json` file: in the console, open AWS CloudFormation, pick the stack, choose **Overview**, then copy what the `Stack Id` property holds.

#### DeploymentAccessStackId Property

The `DeploymentAccessStackId` property points to the AWS CloudFormation stack for the resources that govern access to a deployment.

The [deployment create](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-create) command sets the `DeploymentAccessStackId`. If for whatever reason you'd rather tie the deployment to a deployment stack that already exists, fetch its ARN through the AWS Management Console and write it into the `project-settings.json` file: in the console, open AWS CloudFormation, pick the stack, choose **Overview**, then copy what the `Stack Id` property holds.
