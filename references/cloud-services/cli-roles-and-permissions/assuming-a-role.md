# Using the Cloud Canvas Command Line to Manage Roles and Permissions

<a id="source-using-the-cloud-canvas-command-line-to-manage-roles-and-permissions"></a> <a id="source-using-the-cloud-canvas-command-line-to-manage-roles-and-permissions-1"></a> <a id="source-assuming-a-role"></a> <a id="source-role-management-commands"></a> <a id="source-lmbr_aws-role-add"></a> <a id="source-lmbr_aws-role-remove"></a> <a id="source-lmbr_aws-role-list"></a> <a id="source-output"></a>

The `lmbr_aws` command line tool handles access control for Cloud Canvas Resource Manager. With it you can, for instance, assume a role for a single command, or administer roles, permissions, and role mappings.

### Assuming a Role

An *--assume-role *&lt;role-name&gt;** argument is accepted by most `lmbr_aws` commands, letting you take on a role for the duration of that command.

When you supply it, `<role-name>` has to be the logical resource ID of an IAM role resource that is declared in either the `project-template.json` or `deployment-access-template.json` files.

**Note**
Steer clear of giving a role the same name in both files. Should you do so, the definition from the deployment file wins.

When a deployment access role is named, exactly which role gets used hinges on whichever deployment the command targets. A deployment passed through the `--deployment` argument takes effect directly. With no `--deployment` argument supplied but a user default deployment set, that user default applies. And if no default has been set at all, the project's own default deployment is the one used.

To assume the named role, `lmbr_aws` relies on the AWS credentials you have configured. The way those credentials are resolved is covered under [Configuration](../command-line/configuration.md). Those credentials have to carry permission to assume the role; for the details, consult [Granting a User Permission to Switch Roles].

Up front, before it assumes the role, the `lmbr_aws` tool uses your credentials to pull the project's configuration data from AWS. Permission to read that data comes from the `ProjectAccess` managed policy in the `project-template.json file` together with the `DeploymentAccess` managed policy in the `deployment-access-template.json` file. You may attach whichever of those managed policies applies to any IAM user who contributes to a project or deployment.

Keep in mind that the administrative users set up for an AWS account ordinarily already hold the permissions to assume roles and read project configuration. Such administrative users can typically take any action against any resource the account owns.

### Role Management Commands

The role management commands govern the AWS::IAM::Role resource definitions held in the `project-template.json` and `deployment-access-template.json` files. Once you've used them to alter anything, the project or deployment access stacks have to be updated for your changes to apply. The permissions needed for that step are covered in [Controlling Access to Resources](../controlling-access-to-resources.md).

### lmbr_aws role add

Inserts an AWS IAM role resource definition into the `project-template.json file` or `deployment-access-template.json` file.

****

| Argument | Description |
| --- | --- |
| ‑‑role <role‑name> | Required. The name of the role resource definition. |
| ‑‑project | Optional. When present, specifies that the role resource definition be added to the project-template.json file. Otherwise, the role resource definition is added to the deployment-access-template.json file. |

### lmbr_aws role remove

Deletes an AWS IAM role resource definition out of the `project-template.json file` or `deployment-access-template.json` file.

****

| Argument | Description |
| --- | --- |
| ‑‑role <role‑name> | Required. The name of the role resource definition. |
| ‑‑project | Optional. When present, specifies that the role resource definition be removed from the project-template.json file. Otherwise, the role resource definition is removed from the deployment-access-template.json file. |

### lmbr_aws role list

Reports the AWS IAM role definitions held in the `project-template.json` and/or `deployment-access-template.json` files.

****

| Argument | Description |
| --- | --- |
| ‑‑deployment | Optional. Either --deployment or --project can be specified. If --deployment is specified, only the roles in the deployment-access-template.json file are listed. |
| ‑‑project | Optional. Either --deployment or --project can be specified. If --project is specified, only the roles in the project-template.json file are listed. |

#### Output

What prints out resembles the example below.

```
Scope      Name
---------- -------------------------------------------
Deployment DeploymentAdmin
Deployment DeploymentOwner
Deployment Player
Deployment PlayerLoginRole
Project    ProjectAdmin
Project    ProjectOwner
Project    PlayerAccessTokenExchangeExecution
Project    ProjectResourceHandlerExecution
```

****

| Column | Description |
| --- | --- |
| Scope | Indicates whether the role is defined in the deployment-access-template.json or project-template.json file. |
| Name | Shows the resource definition name. This is the "logical" resource name, not the "physical" resource name which identifies an actual instance of the role. To see the physical resource names, use the lmbr_aws project list-resources or lmbr_aws deployment list-resources command. |
