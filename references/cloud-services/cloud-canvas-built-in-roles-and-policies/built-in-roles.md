# Cloud Canvas Built\-In Roles and Policies

<a id="source-cloud-canvas-built-in-roles-and-policies-adding-aws-resources-to-a-cloud-gem-adding-support-for-new-aws-and-custom-types"></a> <a id="source-overview"></a> <a id="source-cloud-canvas-built-in-roles-and-policies"></a> <a id="source-cloud-canvas-built-in-roles-and-policies-1"></a> <a id="source-built-in-roles"></a> <a id="source-deploymentadmin"></a> <a id="source-deploymentowner"></a> <a id="source-player"></a> <a id="source-projectadmin"></a>

The roles and policies that ship with Cloud Canvas let you govern resource and deployment permissions for your project.

### Built-In Roles

Roles can be declared in your `project-template.json` or `deployment-access-template.json` files by way of the [AWS::IAM:Role] resource. Out of the box, Cloud Canvas Resource Manager sets up the roles listed below for you.

### DeploymentAdmin

Provides limited access to the deployment. It resembles the `DeploymentOwner` role except that it cannot create or remove resource group stacks. As a convenience role, it is safer than `DeploymentOwner`. You can tighten the `DeploymentAdmin` role further by editing the `DeploymentAdminRestrictions` policy definition.

****

| Policy Type | Description |
| --- | --- |
| Assume role | Can be assumed by principles defined in the same AWS account, as allowed by their permissions. |
| Attached | DeploymentAccess, DeploymentOwnerAccess, and DeploymentAdminRestrictions. |
| Inline | Added and removed by the Custom::AccessControl resource handler based on abstract role mappings. |

File location: `\project_name\deployment_name\deployment-access-template.json`.

### DeploymentOwner

Provides complete access to every resource within a deployment. To change the default permissions this role hands out, edit the `DeploymentOwnerAccess` policy definition.

****

| Policy Type | Description |
| --- | --- |
| Assume role | Can be assumed by principles defined in the same AWS account, as allowed by their permissions. |
| Attached | DeploymentAccess and DeploymentOwnerAccess. |
| Inline | Added and removed by the Custom::AccessControl resource handler based on abstract role mappings. |

File location: `\project_name\deployment_name\deployment-access-template.json`.

**Note**
Any permission you add to `DeploymentOwnerAccess` also flows to `DeploymentAdmin`, unless `DeploymentAdminRestrictions` denies it.

### Player

Gives players narrowly scoped access to particular deployment resources, governed by the permissions metadata attached to those resources.

****

| Policy Type | Description |
| --- | --- |
| Assume role | Can be assumed by `cognito-identity.amazonaws.com`. |
| Attached | None. |
| Inline | Added and removed by the Custom::AccessControl resource handler based on abstract role mappings. |

File location: `\project_name\deployment_name\deployment-access-template.json`.

### ProjectAdmin

Provides project administrators limited access across all of the project's deployments. It is much like the `ProjectOwner` role, except it cannot create, update, or delete any deployment whose name begins with "Release." As a convenience role, it is safer than `ProjectOwner`. Tighten the `ProjectAdmin` role further by editing the `ProjectAdminRestrictions` definition.

****

| Policy Type | Description |
| --- | --- |
| Assume role | Can be assumed by [principals] defined in the same AWS account, as allowed by their permissions. |
| Attached | ProjectAccess, ProjectOwnerAccess, and ProjectAdminRestrictions. |
| Inline | Added and removed by the Custom::AccessControl resource handler based on abstract role mappings. |

File location: `\project_name\project-template.json`.

**Warning**
This role is meant to securely "sandbox" what a user does so their actions don't inadvertently spill over onto other projects. Even so, whoever can assume the `ProjectAdmin` role is able to grant themselves more permissions. Since a `ProjectAdmin` user can escalate the role's privileges, treat `ProjectAdmin` as an account administrator role and therefore a possible security risk.
