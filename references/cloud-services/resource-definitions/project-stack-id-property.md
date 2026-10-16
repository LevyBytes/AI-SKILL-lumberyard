# Resource Definitions

<a id="source-projectstackid-property"></a> <a id="source-user-settingsjson"></a> <a id="source-project-template-files"></a> <a id="source-project-templatejson"></a> <a id="source-deployment-templatejson"></a> <a id="source-deployment-access-templatejson"></a> <a id="source-parameters"></a> <a id="source-resources"></a> <a id="source-player"></a> <a id="source-playerloginrole"></a> <a id="source-playerloginidentitypool"></a> <a id="source-playeraccessidentitypool"></a>

The `ProjectStackId` property points to the [AWS CloudFormation stack] for the project. That stack carries the resources Cloud Canvas uses to manage your Lumberyard project. At first, the `ProjectStackId` property is absent from the `local-project-settings.json` file. Once the project stack is created, the `ProjectStackId` property gets written into the file and equals the project's AWS CloudFormation stack ID.

The [project create](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-project-create) command sets the `ProjectStackId` property. If for whatever reason you'd rather tie the project to a project stack that already exists, the AWS Management Console lets you retrieve that stack's ARN for pasting into the `local-project-settings.json` file: in the console, open AWS CloudFormation, pick the stack, choose **Overview**, then copy what the `Stack Id` property holds.

#### user-settings.json

The `user-settings.json` file carries user-specific configuration data. It gets created the first time the Cloud Canvas Resource Manager runs, or the first time `lmbr_aws` runs against a project.

**File Location**
You'll find the `user-settings.json` file at `dev\Cache\{game}\{OS}\user\AWS\user-settings.json`. It sits apart from the `dev\{game}\AWS` directory that holds the other files in this section because it shouldn't go into the project's source control.

**Default AWS Profile**
The `DefaultProfile` section of the `user-settings.json` file holds the AWS profile the `lmbr_aws` command uses for the project. To set the profile for a Cloud Canvas project, run this command:

```
     lmbr_aws profile default --set profile_name
```

For details, see [profile default](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-profile-default).

### Project Template Files

Cloud Canvas project template files are [AWS CloudFormation templates] that declare a project's resources, stacks, and deployment permissions. The project template files are these:
+ `project-template.json`
+ `deployment-template.json`
+ `deployment-access-template.json`

Each of these template files can be rounded out by a matching `*-extensions.json` file. Beginning with Lumberyard 1.10, these files sit in the `\Gems\CloudGemFramework\vN\ResourceManager\resource_manager\templates` directory, where *N* stands for a Cloud Gem framework version number.

### project-template.json

The `project-template.json` file is an [AWS CloudFormation template] declaring project-wide resources that prop up the Cloud Canvas resource management system. On Cloud Canvas Resource Manager, see [Understanding Cloud Canvas Resource Manager](../understanding-cloud-canvas-resource-manager/the-role-of-aws-cloud-formation.md). On security matters, see [Understanding the Resource Manager Security System](../understanding-the-resource-manager-security-system.md).

### deployment-template.json

In Lumberyard versions before 1.10, each of the project's resource groups had its stack defined within the project's copy of the `deployment-template.json` file. Those resources now get folded into the base template before it heads to AWS CloudFormation. To settle which resource group stacks to include, Lumberyard scans the `resource-template.json` files in `AWS\resource-group` subdirectories and in the `AWS` subdirectories of enabled gems.

### deployment-access-template.json

The `deployment-access-template.json` file is an [AWS CloudFormation Template] declaring the resources that secure a deployment. On Cloud Canvas Resource Manager, see [Understanding Cloud Canvas Resource Manager](../understanding-cloud-canvas-resource-manager/the-role-of-aws-cloud-formation.md). On security matters, see [Understanding the Resource Manager Security System](../understanding-the-resource-manager-security-system.md).

#### Parameters

The deployment access stack declares parameters that pin down the deployment and the other resources needed to stand up security for it. Cloud Canvas supplies a value for each of these parameters when a deployment is created.

#### Resources

This section runs through a few of the key resources declared in the example `deployment-access-template.json` file.

##### Player

The `Player` resource lays out the [IAM role] that fixes the access handed to the player. For the game to invoke a Lambda function, for instance, the player needs the `lambda:InvokeFunction` action allowed on that Lambda function resource.

What shapes the role's policies are the `PlayerAccess` metadata elements sitting on resources in the project's resource templates (see [resource-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-resource-template)). The `PlayerAccess` custom resources appearing in the [deployment-access-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-deployment-access-template) and the [resource-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-resource-template) files keep those policies current. The `PlayerAccessIdentityPool` [Amazon Cognito identity pool] resource is what lets players take on this role.

For details, see [PlayerAccessIdentityPool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-deployment-access-template-player-access-identity-pool-resource) and [Controlling Access to Resources](../controlling-access-to-resources.md).

##### PlayerLoginRole

The `PlayerLoginRole` resource lays out the [IAM role] the player briefly takes on as part of logging in.

For details, see [Controlling Access to Resources](../controlling-access-to-resources.md).

##### PlayerLoginIdentityPool

The `PlayerLoginIdentityPool` resource lays out the [Amazon Cognito identity pool] that hands the player a temporary identity while logging in.

For details, see [Controlling Access to Resources](../controlling-access-to-resources.md).

##### PlayerAccessIdentityPool

The `PlayerAccessIdentityPool` resource lays out the [Amazon Cognito identity pool] that grants the player a short-lived identity throughout sign-in.

For details, see [Controlling Access to Resources](../controlling-access-to-resources.md).


Prerequisites: [owning command, object or section context](game-resource-definitions.md).
