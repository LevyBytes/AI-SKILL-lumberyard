# Cloud Canvas Built\-In Roles and Policies: ProjectOwner, ProjectResourceHandlerExecution, Server, Role Scope, Implicit Roles, Managed Policies

<a id="source-projectowner"></a> <a id="source-projectresourcehandlerexecution"></a> <a id="source-server"></a> <a id="source-role-scope"></a> <a id="source-implicit-roles"></a> <a id="source-managed-policies"></a>

Provides project administrators complete access to all of the project's resources. To change the default permissions this role grants, edit the `ProjectOwnerAccess` policy definition.

****

| Policy Type | Description |
| --- | --- |
| Assume role | Can be assumed by [principals] defined in the same AWS account, as allowed by their permissions. |
| Attached | ProjectAccess and ProjectOwnerAccess. |
| Inline | Added and removed by the Custom::AccessControl resource handler based on abstract role mappings. |

File location: `\project_name\project-template.json`.

**Warning**
This role is meant to securely "sandbox" what a user does so their actions don't inadvertently spill over onto other projects. Even so, whoever can assume the `ProjectOwner` role is able to grant themselves more permissions. Since a `ProjectOwner` user can escalate the role's privileges, treat `ProjectOwner` as an account administrator role and therefore a possible security risk.
Any permission added to `ProjectOwnerAccess` is likewise granted to `ProjectAdmin`, unless `ProjectAdminRestrictions` denies it.

### ProjectResourceHandlerExecution

Provides the `ProjectResourceHandler` Lambda function the permissions it needs to run. Through this role, Cloud Canvas Resource Manager is allowed to use AWS CloudFormation custom resources for stack operations. For details, see [Access Scenarios and the ProjectResourceHandler](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-setting-access-permissions.md).

****

| Policy Type | Description |
| --- | --- |
| Assume role | Can be assumed by the AWS Lambda service. |
| Attached | None. |
| Inline | ProjectAccess. |

File location: `\project_name\project-template.json`.

### Server

Provides Lumberyard dedicated server builds access to selected deployment resources, governed by the permissions metadata on those resources.

****

| Policy Type | Description |
| --- | --- |
| Assume role | Can be assumed by `cognito-identity.amazonaws.com`. |
| Attached | None. |
| Inline | Added and removed by the Custom::AccessControl resource handler based on abstract role mappings. |

File location: `\project_name\deployment_name\deployment-access-template.json`.

### Role Scope

Which resources a role can reach is decided by the configuration file you declare that role in.

****

| File | Scope |
| --- | --- |
| project-template.json | Applies to all resources in all resource groups for all deployments. Only a single instance of the role is created for the entire project. |
| deployment-template.json | Applies to all resources in all resource groups for a specific deployment. A separate instance of the role is created for each deployment. |

The `lmbr_aws` command line tool can be used to manage the role definitions held in the `project-template.json` and `deployment-access-template.json` files. For details, see [Using the Cloud Canvas Command Line to Manage Roles and Permissions](../cli-roles-and-permissions/assuming-a-role.md).

### Implicit Roles

Certain Cloud Canvas custom resources generate roles of their own. As an example, a Lambda function on execution takes on the role produced by the `Custom::LambdaConfiguration` resource, and when API Gateway invokes a Lambda function or reaches other resources, it takes on the role produced by the `Custom::ServiceApi` resource. Putting these custom resources in a `resource-group-template.json` file triggers creation of these implicit roles (and their deletion when the resource is removed). For the names of these implicit roles, see [Implicit Role Mappings](role-mapping-metadata.md).

### Managed Policies

To define permissions that get shared across any number of roles, use `AWS::IAM::ManagedPolicy` resources. The managed policies below come predefined in Cloud Canvas:

****

| Policy | File | Description |
| --- | --- | --- |
| CloudGemPortalUserAccess | project-template.json | Provides user-only access to the Cloud Gem Portal. Does not extend to Cloud Gem Portal administrator features such as user management or project logs. |
| ProjectAccess | project-template.json | Sets out the permissions required to read the project and deployment configuration before any project-wide role can be assumed. For details, see [Assuming a Role](../cli-roles-and-permissions/assuming-a-role.md). |
| ProjectOwnerAccess | project-template.json | Sets out the default permissions handed to the ProjectOwner and ProjectAdmin roles. |
| ProjectAdminRestrictions | project-template.json | Sets out the restrictions on the ProjectOwnerAcess policy that apply only to the ProjectAdmin role. |
| DeploymentAccess | deployment-access-template.json | Sets out the permissions required to read project and deployment configuration before any deployment-specific role can be assumed. For details, see [Assuming a Role](../cli-roles-and-permissions/assuming-a-role.md). |
| DeploymentOwnerAccess | deployment-access-template.json | Sets out the default permissions handed to the DeploymentOwner and DeploymentAdmin roles. |
| DeploymentAdminRestrictions | deployment-access-template.json | Sets out the restrictions on the DeploymentOwnerAccess policy that apply only to the DeploymentAdmin role. |

The `ProjectAdmin` and `DeploymentAdmin` roles receive the same permissions as the `ProjectOwner` and `DeploymentOwner` roles, less whatever the `ProjectAdminRestrictions` and `DeploymentAdminRestrictions` managed policies specifically deny. Put another way, an "admin" gets all of an "owner's" permissions minus the particular actions an "admin" shouldn't be allowed to take.


Prerequisites: [owning command, object or section context](built-in-roles.md).
