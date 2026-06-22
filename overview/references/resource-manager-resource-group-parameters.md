# Resource Manager Resource Group Parameters, Resource Manager In Depth, Understanding The Resource Manager Security System, Using The Cloud Canvas Command Line To Manage Roles And Permissions ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Resource Manager Resource Group Parameters; Resource Manager in Depth; Understanding the Resource Manager Security System; Using the Cloud Canvas Command Line to Manage Roles and Permissions; Setting Up a Project to Use Resource Manager.

## Resource Manager Resource Group Parameters

### Resource Manager Resource Group Parameters

Cloud Canvas Resource Manager relies on AWS CloudFormation templates to spell out the AWS resources a project needs. Those AWS CloudFormation templates can carry parameters, whose values you supply at the point a template builds or refreshes a stack.

AWS CloudFormation template parameters come in handy when you want separate deployments of a resource group set up differently. You might, for example, configure an internal test instance of Amazon DynamoDB with lower throughput than a public one.

Work through the steps below to put AWS CloudFormation template parameters to use for your resource groups.

**To use template parameters**

1. [Define a parameter in the AWS CloudFormation template]. A default value for the parameter is required. Take care not to delete or alter the parameter definitions Cloud Canvas relies on (`ConfigurationBucket` or `ConfigurationKey`, for example).

1. [Reference the parameter] as you define a resource. Parameters can feed values into resource properties, including passing settings to Lambda functions by way of the Cloud Canvas [Custom::LambdaConfiguration](cloud-canvas-custom-resources.md#cloud-canvas-custom-resources-lambda-configuration) resource.

1. Reach for the `lmbr_aws parameter list`, `parameter set`, and `parameter clear` commands to view and set parameter values. These commands are covered later in this document.

1. Update (or create) the resource group stack with the `lmbr_aws resource-group upload` command, or click **Upload Resources** in the Cloud Canvas Resource Manager window inside Lumberyard Editor.

### Parameter Configuration

A project's parameter configuration is kept in a [**project-settings.json**](cloud-canvas-resource-deployments.md#cloud-canvas-project-settings) file object within the project's configuration bucket. The project's AWS CloudFormation stack template defines that bucket.

You can supply parameter values for one specific deployment or for every deployment by dropping the `*` wildcard in where a deployment name would go. The same goes for resource groups: use `*` in place of a resource group name to cover them all. When you give a parameter value for both a wildcard (`*`) entry and a named entry, the named entry's value overrides the wildcard's.

The table below lists the `lmbr_aws` commands for listing, setting, and clearing parameter values. Your project has to be initialized (that is, a project stack must already exist) before you can list, set, or clear parameter values. For how to use each, follow the matching links in the table.

****

| `lmbr_aws` command | Description |
| --- | --- |
| [parameter list](cloud-canvas-command-line.md#cloud-canvas-command-line-parameter-list) | Lists the parameters currently configured for your project. |
| [parameter set](cloud-canvas-command-line.md#cloud-canvas-command-line-parameter-set) | Sets parameter configuration for your project. |
| [parameter clear](cloud-canvas-command-line.md#cloud-canvas-command-line-parameter-clear) | Clears the specified parameter configuration for your project. |

## Resource Manager in Depth

### Resource Manager in Depth

Getting good use out of Cloud Canvas Resource Manager is central to any cloud-connected game project's success. What follows is in-depth material aimed at software engineers.

For background on permissions in Resource Manager, see [Understanding the Resource Manager Security System](cloud-canvas-rm-security.md).

**Topics**
+ [Understanding Resource Status Descriptions](cloud-canvas-ui-rm-resource-status-descriptions.md)
+ [Editing Resource Manager Files](cloud-canvas-ui-rm-text-editing.md)
+ [Working with JSON Files](cloud-canvas-ui-rm-json-file-nodes.md)
+ [Viewing the Cloud Canvas Progress Log](cloud-canvas-ui-rm-progress-log.md)
+ [Working with Resource Groups](cloud-canvas-ui-rm-resource-groups.md)
+ [Resource Definitions](cloud-canvas-resource-definitions.md)
+ [Permissions Metadata for Resource Definitions](permissions-metadata-for-resource-definitions.md)
+ [Importing Resource Definitions into Cloud Canvas](cloud-canvas-ui-rm-resource-importer.md)
+ [Resource Deployments](cloud-canvas-resource-deployments.md)
+ [Resource Mappings](cloud-canvas-resource-mappings.md)
+ [Resource Manager Resource Group Parameters](cloud-canvas-resource-group-parameters.md)
+ [Custom Resources](cloud-canvas-custom-resources.md)

## Understanding the Resource Manager Security System

### Understanding the Resource Manager Security System

A rich set of capabilities for locking down your Amazon Lumberyard project and the cloud-connected resources tied to it ships with Cloud Canvas Resource Manager. With it you decide what access team members, players, and Lambda functions have to project resources, and you can layer on other custom access-control settings for the project as well.

**Topics**
+ [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md)
+ [Cloud Canvas Built-In Roles and Policies](cloud-canvas-built-in-roles-and-policies.md)
+ [Player Identity](cloud-canvas-rm-security-player-identity.md)
+ [Using the Cloud Canvas Command Line to Manage Roles and Permissions](cloud-canvas-rm-security-lmbr-aws.md)
+ [Improve Security with a Custom Domain Name](cloud-canvas-setup-custom-domain-name.md)

## Using the Cloud Canvas Command Line to Manage Roles and Permissions

### Using the Cloud Canvas Command Line to Manage Roles and Permissions

The `lmbr_aws` command line tool handles access control for Cloud Canvas Resource Manager. With it you can, for instance, assume a role for a single command, or administer roles, permissions, and role mappings.

### Assuming a Role

An *--assume-role *<role-name>** argument is accepted by most `lmbr_aws` commands, letting you take on a role for the duration of that command.

When you supply it, `<role-name>` has to be the logical resource ID of an IAM role resource that is declared in either the `project-template.json` or `deployment-access-template.json` files.

**Note**
Steer clear of giving a role the same name in both files. Should you do so, the definition from the deployment file wins.

When a deployment access role is named, exactly which role gets used hinges on whichever deployment the command targets. A deployment passed through the `--deployment` argument takes effect directly. With no `--deployment` argument supplied but a user default deployment set, that user default applies. And if no default has been set at all, the project's own default deployment is the one used.

To assume the named role, `lmbr_aws` relies on the AWS credentials you have configured. The way those credentials are resolved is covered under [Configuration](cloud-canvas-command-line.md#cloud-canvas-command-line-configuration). Those credentials have to carry permission to assume the role; for the details, consult [Granting a User Permission to Switch Roles].

Up front, before it assumes the role, the `lmbr_aws` tool uses your credentials to pull the project's configuration data from AWS. Permission to read that data comes from the `ProjectAccess` managed policy in the `project-template.json file` together with the `DeploymentAccess` managed policy in the `deployment-access-template.json` file. You may attach whichever of those managed policies applies to any IAM user who contributes to a project or deployment.

Keep in mind that the administrative users set up for an AWS account ordinarily already hold the permissions to assume roles and read project configuration. Such administrative users can typically take any action against any resource the account owns.

### Role Management Commands

The role management commands govern the [AWS::IAM::Role](cloud-canvas-built-in-roles-and-policies.md) resource definitions held in the `project-template.json` and `deployment-access-template.json` files. Once you've used them to alter anything, the project or deployment access stacks have to be updated for your changes to apply. The permissions needed for that step are covered in [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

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

### Permission Metadata Management

CloudCanvas [`Permissions` metadata](permissions-metadata-for-resource-definitions.md) attached to resource definitions in the `resource-group-template.json` files is what the permission metadata management commands operate on. As before, after any change made with them you must update the project or deployment access stacks for the change to apply. The permissions for that step are described in [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

### lmbr_aws permission add

Attaches Cloud Canvas `Permissions` metadata to a resource definition within a `resource-group-template.json` file.

****

| Argument | Description |
| --- | --- |
| ‑‑resource‑group <resource‑group‑name> | Required. The name of a resource group. The metadata will be added to a resource definition in that resource group's resource-group-template.json file. |
| ‑‑resource <resource‑name> | Required. The name of the resource definition in the resource-group-template.json file. |
| ‑‑role <abstract‑role‑name> | Required. Identifies the role that is granted the permission. |
| ‑‑action <action> [<action> ...] | Required. The action that is allowed. You can specify more than one action. |
| ‑‑suffix <suffix> [<suffix> ...] | Optional. A string appended to the resource ARN. You can specify more than one suffix. |

### lmbr_aws permission remove

Strips Cloud Canvas `Permissions` metadata off a resource definition within a `resource-group-template.json` file.

****

| Argument | Description |
| --- | --- |
| ‑‑resource‑group <resource‑group‑name> | Required. The name of a resource group. The metadata is removed from a resource definition in the specified resource group's resource-group-template.json file. |
| ‑‑resource <resource‑name> | Required. The name of the resource definition in the resource-group-template.json file. |
| ‑‑role <abstract‑role‑name> | Required. Identifies the roles from which permissions are removed. |
| ‑‑action <action> [<action> ...] | Optional. The action that is removed. You can specify more than one action. If not specified, all permissions for the role are removed. |
| ‑‑suffix <suffix> [<suffix> ...] | Optional. A string appended to the resource ARN, which is removed. You can specify more than one suffix. |

### lmbr_aws permission list

Strips Cloud Canvas `Permissions` metadata off a resource definition within a `resource-group-template.json` file.

****

| Argument | Description |
| --- | --- |
| ‑‑resource‑group <resource‑group‑name> | Optional. Lists the metadata from resource definitions in the resource group's resource-group-template.json file. The default lists permissions from all resource groups. |
| ‑‑resource <resource‑name> | Optional. The name of the resource definition in the resource-group-template.json file. The default lists metadata from all resource definitions. |
| ‑‑role <abstract‑role‑name> | Optional. Lists metadata for the specified abstract role. The default lists metadata for all abstract roles. |

#### Output

What prints out resembles the example below.

```
Resource Group Resource             Resource Type         Roles          Actions                                              ARN Suffixes
-------------- -------------------- --------------------- -------------- ---------------------------------------------------- ------------
DynamicContent ContentBucket        AWS::S3::Bucket       ServiceLambda  s3:GetObject                                         /*
DynamicContent ContentBucket        AWS::S3::Bucket       ContentRequest s3:*                                                 /*
DynamicContent ContentRequest       AWS::Lambda::Function Player         lambda:InvokeFunction
DynamicContent ServiceLambda        AWS::Lambda::Function ServiceApi     lambda:InvokeFunction
DynamicContent StagingSettingsTable AWS::DynamoDB::Table  ServiceLambda  dynamodb:GetItem, dynamodb:Scan, dynamodb:UpdateItem
DynamicContent StagingSettingsTable AWS::DynamoDB::Table  ContentRequest dynamodb:GetItem
```

****

| Column | Description |
| --- | --- |
| Resource Group | Shows the resource group where the permission metadata was found. |
| Resource | Shows the name of the resource definition with the metadata. |
| Resource Type | Shows the type of the resource definition with the metadata. |
| Roles | Shows the abstract roles specified by the permission metadata. |
| Actions | Shows the actions specified by the permission metadata. |
| ARN Suffixes | Shows the suffix added to the resource ARN, as specified by the permission metadata. |

**Tip**
For a rundown of every resource the game client lets players reach, run:

```
lmbr_aws permission list --role Player
```

### Role Mapping Metadata Management

The role mapping metadata management commands work on CloudCanvas `RoleMappings` metadata sitting on `AWS::IAM:Role` resource definitions within the `project-template.json` and `deployment-access-template.json` files. Once again, any change you make with them only applies after you update the project or deployment access stacks. The permissions for that are explained in [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

### lmbr_aws role-mapping add

Attaches Cloud Canvas `RoleMappings` metadata to an AWS IAM role definition within the `project-template.json` or `deployment-access-template.json` file.

****

| Argument | Description |
| --- | --- |
| ‑‑role <role‑name> | Required. The name of the role resource definition. |
| ‑‑pattern <abstract‑role‑pattern> | Identifies the abstract roles mapped to the role. Has the form <resource-group-name>.<abstract-role-name>, where <resource-group-name> can be *. |
| ‑‑allow | Either --allow or --deny must be specified. Indicates that the permissions requested for the abstract role are allowed. |
| ‑‑deny | Either --allow or --deny must be specified. Indicates that the permissions requested for the abstract role are denied. |
| ‑‑project | Optional. Indicates that the role definition is in the project-template.json file. The default is for the role definition to be in the deployment-access-template.json file. |

### lmbr_aws role-mapping remove

Deletes an AWS IAM role resource definition out of the `project-template.json file` or `deployment-access-template.json` file.

****

| Argument | Description |
| --- | --- |
| ‑‑role <role‑name> | Required. The name of the role resource definition. |
| ‑‑pattern <abstract‑role‑pattern> | Identifies the abstract roles mapped to the role. Has the form <resource-group-name>.<abstract-role-name>, where <resource-group-name> can be *. |
| ‑‑project | Optional. Indicates that the role definition is in the project-template.json file. The default is for the role definition to be in the deployment-access-template.json file. |

### lmbr_aws role-mapping list

Reports the AWS IAM role definitions held in the `project-template.json` and/or `deployment-access-template.json` files.

****

| Argument | Description |
| --- | --- |
| ‑‑role <role‑name> | Required. The role definition with the metadata to list. The default is to list metadata from all role definitions. |
| ‑‑pattern <abstract‑role‑pattern> | The abstract role pattern specified by the metadata listed. The default is to list metadata with any abstract role pattern. |
| ‑‑deployment | Optional. Either --deployment or --project can be specified. Lists metadata from role definitions in the deployment-access-template.json file. The default is to list metadata from role definitions in the project-template.json and deployment-access-template.json files. |
| ‑‑project | Optional. Either --deployment or --project can be specified. Lists metadata from role definitions in the project-template.json file. The default is to list metadata from role definitions in the project-template.json and deployment-access-template.json files. |

#### Output

What prints out resembles the example below.

```
Scope      Actual Role                     Abstract Role                 Effect
---------- ------------------------------- ----------------------------- ------
Deployment DeploymentAdmin                 *.DeploymentAdmin             Allow
Deployment DeploymentOwner                 *.DeploymentAdmin             Allow
Deployment DeploymentOwner                 *.DeploymentOwner             Allow
Deployment Player                          *.Player                      Allow
Project    ProjectAdmin                    *.ProjectAdmin                Allow
Project    ProjectOwner                    *.ProjectAdmin                Allow
Project    ProjectOwner                    *.ProjectOwner                Allow
```

****

| Column | Description |
| --- | --- |
| Scope | Shows whether the role mapping came from the project-template.json or deployment-access-template.json files. |
| Actual Role | Shows the name of the role resource definition with the mapping metadata. |
| Abstract Role | Shows the abstract roles (as specified on permission metadata) that map to the role. |
| Effect | Shows whether the permissions requested for the abstract role are allowed or denied. |

## Setting Up a Project to Use Resource Manager

### Setting Up a Project to Use Resource Manager

Once you've initialized Cloud Canvas Resource Manager so your Amazon Lumberyard project can talk to AWS, Resource Manager lets you set up the project's stacks.

**Topics**
+ [Initializing Cloud Canvas Resource Manager](cloud-canvas-ui-rm-initialize.md)
+ [Working with Project Stacks](cloud-canvas-ui-rm-project-stack.md)
