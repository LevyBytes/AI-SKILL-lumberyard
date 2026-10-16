# Controlling Access to Resources

<a id="source-controlling-access-to-resources-improve-security-with-a-custom-domain-name-cloud-canvas-software-engineering-guide-testing-different-mappings"></a> <a id="source-overview"></a> <a id="source-controlling-access-to-resources"></a> <a id="source-controlling-access-to-resources-1"></a> <a id="source-access-scenarios-and-projectresourcehandler"></a> <a id="source-using-the-customaccesscontrol-resource"></a> <a id="source-customaccesscontrol-resource-definitions"></a> <a id="source-setting-access-permissions"></a>

Getting access permissions right is what lets Cloud Canvas Resource Manager keep your project's cloud-connected features secure.

### Access Scenarios and ProjectResourceHandler

There are a handful of access scenarios that Cloud Canvas Resource Manager has to accommodate. You're free to define further roles with finer-grained permissions, but the core requirements are laid out in the table below.

Illustration: Cloud Canvas core access requirement ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-setting-access-permissions.md)).

Anyone on a project team needs to be able to stand up resource group stacks holding arbitrary resources, yet must not be able to create or alter roles and policies. That requirement brings real complexity with it. Certain resources, Lambda functions among them, expect the game developer to also supply a role that the resource assumes. So the developer has to be able to create those roles and look after their policies. Handing IAM permissions like that straight to team members, however, would in effect turn them into administrators.

Cloud Canvas Resource Manager threads this needle, delivering the necessary capability while still capping what a team member can do directly, by way of AWS CloudFormation custom resources. Its custom resource handlers live in the `ProjectResourceHandler` Lambda function within the project stack. That Lambda function's execution role (`ProjectResourceHandlerExecution`) holds the permissions Cloud Canvas Resource Manager needs, and those permissions are never extended to project team members.

Take the `Custom::AccessControl` resource, covered in depth further on, as an example: it handles the inline policies on the various roles. It carries those actions out for the project team member. But the `Custom::AccessControl` handler still has to determine what belongs in those policies, and it can't take the team member's word for it. Instead it assembles the data from trusted origins. To pull that off, `AccessControl` reads metadata that AWS CloudFormation holds on resource definitions, and it also builds ARNs for the stack's resources as AWS CloudFormation identifies them. The upshot is that only someone with permission to update the stack can shape the policies built for the resources inside it.

Illustration: Cloud Canvas flow of permissions ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-setting-access-permissions.md)).

### Using the Custom::AccessControl Resource

As noted above, the security of Cloud Canvas Resource Manager rests on IAM roles plus the credentials that come from assuming them. Why responsibility for the inline policies on those roles falls to Cloud Canvas Resource Manager is spelled out earlier under [Access Scenarios and ProjectResourceHandler](controlling-access-to-resources.md).

This part walks through the data the `Custom::AccessControl` resource handler relies on to configure the project's roles. You have to declare a `Custom::AccessControl` resource in these templates:

****

| Template | Description |
| --- | --- |
| project-template.json | Triggers an update to the policies on whichever roles are declared in the project-template.json file. Such roles may grant reach to any resource declared in any resource group, spanning every deployment. |
| deployment-access-template.json | Triggers an update to the policies on the roles declared in the deployment-access-template.json file. Those roles may grant reach to any resource within a particular deployment. |
| resource-group-template.json | Triggers an update to the policies on the roles declared across the project-template.json and deployment-access-template.json files. Here only the permissions tied to the resource declared in the resource-group-template.json file change. And for roles coming from the deployment-access-template.json file, the update touches only those role instances belonging to the deployment whose resource group stack is involved. |

The diagram that follows depicts this flow. It shows which metadata gets read and which roles get updated as a resource group stack, deployment access stack, or project stack is updated.

Illustration: Configuration of project roles ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-setting-access-permissions.md)).

### Custom::AccessControl Resource Definitions

These are the properties the `Custom::AccessControl` resource accepts:

****

| Property | Description |
| --- | --- |
| ConfigurationBucket | Names the configuration bucket belonging to the project. You have to supply this one. |
| ConfigurationKey | Points to the spot inside the configuration bucket that holds the data for the stack operation. The custom resource handler counts on this value being different on every update, though; a property shift like that is what makes AWS CloudFormation fire the custom resource handler on each stack operation. |
| ServiceToken | Names the Lambda function called for the custom resource. It ought to be the project-wide ProjectResourceHandler Lambda function declared in the project-template.json file. |

In the `Custom::AccessControl` resource definition, the `DependsOn` attribute has to enumerate the resources below.
+ Every resource across the `project-template.json`, `deployment-access-template.json`, or `resource-group-template.json` files that supplies permissions metadata.

+ Every `AWS::IAM::Role` resource carrying `RoleMapping` metadata.

+ Any custom resources that bring implicit roles into being, such as `Custom::LambdaConfiguration` and `Custom::ServiceApi` resources.

Let the AWS CLI handle roles and permissions and those resources get listed automatically. Edit the files by hand, though, and keeping these dependencies intact is on you. Lose them, and `Custom::AccessControl` may get updated ahead of the other resources. Should that happen, `Custom::AccessControl` is working from stale metadata rather than the latest, and the changes you meant to make might never take effect.

### Setting Access Permissions

To learn how to set `Custom::AccessControl` permissions, refer to [Permissions Metadata for Resource Definitions](permissions-metadata-for-resource-definitions.md).
