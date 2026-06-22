# Cloud Canvas Built In Roles And Policies, Adding Aws Resources To A Cloud Gem, Adding Support For New Aws And Custom Types

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Cloud Canvas Built\-In Roles and Policies; Adding AWS Resources to a Cloud Gem; Adding Support for New AWS:: and Custom:: Types.

## Cloud Canvas Built\-In Roles and Policies

### Cloud Canvas Built-In Roles and Policies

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

### ProjectOwner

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

Provides the `ProjectResourceHandler` Lambda function the permissions it needs to run. Through this role, Cloud Canvas Resource Manager is allowed to use AWS CloudFormation custom resources for stack operations. For details, see [Access Scenarios and the ProjectResourceHandler](cloud-canvas-setting-access-permissions.md).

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

The `lmbr_aws` command line tool can be used to manage the role definitions held in the `project-template.json` and `deployment-access-template.json` files. For details, see [Using the Cloud Canvas Command Line to Manage Roles and Permissions](cloud-canvas-rm-security-lmbr-aws.md).

### Implicit Roles

Certain Cloud Canvas custom resources generate roles of their own. As an example, a Lambda function on execution takes on the role produced by the `Custom::LambdaConfiguration` resource, and when API Gateway invokes a Lambda function or reaches other resources, it takes on the role produced by the `Custom::ServiceApi` resource. Putting these custom resources in a `resource-group-template.json` file triggers creation of these implicit roles (and their deletion when the resource is removed). For the names of these implicit roles, see [Implicit Role Mappings](#cloud-canvas-rm-security-roles-policies-implicit-role-mappings).

### Managed Policies

To define permissions that get shared across any number of roles, use `AWS::IAM::ManagedPolicy` resources. The managed policies below come predefined in Cloud Canvas:

****

| Policy | File | Description |
| --- | --- | --- |
| CloudGemPortalUserAccess | project-template.json | Provides user-only access to the Cloud Gem Portal. Does not extend to Cloud Gem Portal administrator features such as user management or project logs. |
| ProjectAccess | project-template.json | Sets out the permissions required to read the project and deployment configuration before any project-wide role can be assumed. For details, see [Assuming a Role](cloud-canvas-rm-security-lmbr-aws.md#cloud-canvas-rm-security-lmbr-aws-assuming-a-role). |
| ProjectOwnerAccess | project-template.json | Sets out the default permissions handed to the ProjectOwner and ProjectAdmin roles. |
| ProjectAdminRestrictions | project-template.json | Sets out the restrictions on the ProjectOwnerAcess policy that apply only to the ProjectAdmin role. |
| DeploymentAccess | deployment-access-template.json | Sets out the permissions required to read project and deployment configuration before any deployment-specific role can be assumed. For details, see [Assuming a Role](cloud-canvas-rm-security-lmbr-aws.md#cloud-canvas-rm-security-lmbr-aws-assuming-a-role). |
| DeploymentOwnerAccess | deployment-access-template.json | Sets out the default permissions handed to the DeploymentOwner and DeploymentAdmin roles. |
| DeploymentAdminRestrictions | deployment-access-template.json | Sets out the restrictions on the DeploymentOwnerAccess policy that apply only to the DeploymentAdmin role. |

The `ProjectAdmin` and `DeploymentAdmin` roles receive the same permissions as the `ProjectOwner` and `DeploymentOwner` roles, less whatever the `ProjectAdminRestrictions` and `DeploymentAdminRestrictions` managed policies specifically deny. Put another way, an "admin" gets all of an "owner's" permissions minus the particular actions an "admin" shouldn't be allowed to take.

### Role Mapping Metadata

The `AbstractRole` property inside the `Permission` metadata object doesn't name the concrete role that ends up with the permission described. Those values have to be mapped onto real IAM roles. That arrangement lets you organize roles however suits your project, and it spares you from having to alter the permissions that individual resource groups define.

Being able to map abstract roles onto real IAM roles matters when a cloud gem is used across several projects or comes from a third party. A cloud gem obtained from a third party may carry roles that differ from the ones your organization uses. (A cloud gem is a [Lumberyard gem](gems-system-gems.md) that relies on the AWS resources defined by a Cloud Canvas Resource Group. For details, see [Cloud Gems](cloud-canvas-cloud-gems-intro.md).)

To figure out which abstract roles correspond to a given physical role, the `Custom::AccessControl` resource inspects the CloudCanvas `RoleMappings` metadata on `AWS::IAM::Role` resources. In the example below, the `CustomerSupport` abstract role from every resource group is mapped onto the `DevOps` physical role.

```
...

"DevOps": {
    "Type": "AWS::IAM::Role",
    "Properties": {
        "Path": { "Fn::Join": [ "", [ "/", { "Ref": "ProjectStack" }, "/", { "Ref": "DeploymentName" }, "/" ]] }
    },
    "Metadata": {
        "CloudCanvas": {
            "RoleMappings": [
                {
                    "AbstractRole": [ "*.CustomerSupport" ],
                    "Effect": "Allow"
                }
            ]
        }
    }
},

...
```

The properties below are available on each Cloud Canvas `RoleMapping` metadata object.

****

| Property | Description |
| --- | --- |
| AbstractRole | Required string or list of strings of the form <resource-group-name>.<abstract-role-name>. To match abstract roles defined in any resource group, use * for the <resource-group-name>. To match abstract roles defined only in a specific resource group, use an actual resource group name. |
| Effect | Required string. Must be either Allow, to allow an action defined by permission metadata, or Deny to deny an action. This is used as the [Effect] property in a statement in the policy. |

The `lmbr_aws` command line tool can be used to manage `RoleMappings` metadata on role resource definitions in the `project-template.json` and `deployment-access-template.json` files. For details, see Using the Cloud Canvas Command Line to Manage Roles and Permissions.

### Default Role Mappings

Role mappings are predefined in Cloud Canvas for the roles below:

****

| Role | File | Default Role Mapping |
| --- | --- | --- |
| ProjectResourceHandlerExecution | project-template.json | none |
| ProjectOwner | project-template.json | *.ProjectAdmin *.ProjectOwner |
| ProjectAdmin | project-template.json | *.ProjectAdmin |
| DeploymentOwner | deployment-access-template.json | *.DeploymentAdmin *.DeploymentOwner |
| DeploymentAdmin | deployment-access-template.json | *.DeploymentAdmin |
| Player | deployment-access-template.json | *.Player |
| Server | deployment-access-template.json | *.Server |

### Implicit Role Mappings

As noted under [Implicit Roles](#cloud-canvas-rm-security-roles-policies-implicit-roles), role mappings get defined automatically for the implicit roles that Cloud Canvas resources such as `Custom::LambdaConfiguration` create. Such mappings come into play only with permission metadata residing in the same `resource-group-template.json` file as the custom resource that creates the role. Which abstract-role name the permission metadata uses to point at an implicit role hinges on the custom resource type.

****

| **Resource** | **Implicit Role Name** |
| --- | --- |
| Custom::LambdaConfiguration | The name of the Lambda function, as specified by the Function property in the Custom::LambdaConfiguration resource definition. This is also the logical ID of the AWS::Lambda::Function resource. |
| Custom::ServiceApi | The logical ID of the Custom::ServiceApi resource. |

## Adding AWS Resources to a Cloud Gem

### Adding AWS Resources to a Cloud Gem

You can run Cloud Canvas cloud gems straight away, without ever touching the code or the [Cloud Gem Framework](cloud-canvas-cloud-gem-framework-intro.md) underneath them. Even so, you may want to tweak existing cloud gems or author your own, perhaps to hand out to others. In that case you might have to support extra AWS CloudFormation types past the ones Cloud Canvas covers natively. This topic explains how.

Each Cloud Canvas gem ships AWS CloudFormation templates declaring the AWS resources the gem needs. AWS CloudFormation templates accept AWS resource types, which carry the `AWS::` prefix. They also accept `AWS::CloudFormation::CustomResource` custom resource types, along with any type prefixed `Custom::`.

A cloud gem's template file lives at `lumberyard_version\dev\Gems\gem_name\AWS\resource_template.json`. That `resource_template.json` file is a Cloud Canvas-specific flavor of an AWS CloudFormation template that adds metadata particular to Cloud Canvas.

Although AWS CloudFormation templates cover a broad catalog of AWS resource types, Cloud Canvas gem templates work with a narrower set. When building a Cloud Canvas gem, your options are:
+ Use one of the subset of `AWS::`-namespace types that Cloud Canvas supports directly (nothing extra required).
+ Add support for `AWS::` types that Cloud Canvas doesn't yet support.
+ Add your own `Custom::*` resource types that run custom Lambda function code whenever instances of that type are created, modified, or deleted.

Custom resources offer a solid path for wiring in your in-house services and for getting at AWS services that aren't supported directly.

**Topics**
+ [Resource Type Specification](cloud-canvas-cgf-adding-aws-resources-resource-type-specification.md)
+ [Adding Support for New AWS:: and Custom:: Types](cloud-canvas-cgf-adding-aws-resources-adding-support-for-new-aws-and-custom-types.md)
+ [Versioning of Custom Resources](cloud-canvas-cgf-adding-aws-resources-versioning.md)

## Adding Support for New AWS:: and Custom:: Types

### Adding Support for New AWS:: and Custom:: Types

Creating a `Custom::` type and creating an `AWS::` type take nearly the same steps. What sets them apart is that a custom type has to run a Lambda function whenever an instance is created, updated, or deleted. So a custom type must supply values for `LambdaConfiguration` (and optionally for `LambdaTimeout`) plus `HandlerFunction`. An AWS type only needs to call a Lambda function when it can't derive its ARN through plain string substitution of the values in the `ArnFormat` field. That's why, for the bulk of AWS types, you can leave the `LambdaConfiguration`, `LambdaTimeout`, and `HandlerFunction` fields out of the template altogether.

**To add an `AWS::` resource type**

1. Should your gem lack a `project-template.json` file in its `AWS` directory, create one with the structure below:

```
   {
       "Resources": {
       }
   }
   ```

1. Within your `project-template.json` file, add a new resource of type `Custom::ResourceTypes`. Give it properties matching the [Resource Type Specification](cloud-canvas-cgf-adding-aws-resources-resource-type-specification.md). A single `Custom::ResourceTypes` entry can hold multiple resource definitions.

1. To attach a resource definition carrying the `AWS::`-prefixed typename, take one of these paths:
   + When the ARN can be derived easily from the region, account ID, and resource name fields, put the matching formatting pattern in the `ArnFormat` field.
   + When the ARN can't be derived easily from the region, account ID, and resource name fields, carry out the steps below:

1. Set up a uniquely named *lambda-directory-name* directory for your gem like this:

`AWS\project-code\lambda-code\lambda-directory-name\resource_types`

1. Inside your `Resources` block, add a resource keyed by a custom *<lambda-resource-name>* name. Build the *<lambda-resource-definition>* body per the [Resource Type Specification](cloud-canvas-cgf-adding-aws-resources-resource-type-specification.md).

1. Swap the *lambda-directory-name* in the definition for the *lambda-directory-name* you set up.

1. Put the `LambdaConfiguration` field (and optionally the `LambdaTimeout` field) into the top-level `Properties` section of your resource definition. Swap *<lambda-resource-name>* for your *<lambda-resource-name>* in the *<lambda-configuration>* block.

1. Write a Lambda function whose job is to hand back the ARN of a resource of your type. Drop the Lambda function into your gem's `AWS\project-code\lambda-code\lambda-directory-name\resource_types` directory.

1. Attach an `ArnFunction` field to your resource definition as a dictionary. Inside that dictionary, include the following:
      + Set the `Function` field to the handler name in `Module.Function` form.
      + Should your function need to reach any AWS services, add a `PolicyStatement` field and populate it with the required policy statements.

1. Supply any pertinent display information or links through the `DisplayInfo` field.

1. Add a resource of your `AWS::`-prefixed type into your `resource-template.json` file.

**To add a `Custom::` resource type**

1. Should your gem not yet hold a `project-template.json` file in its AWS directory, create one with the structure below:

```
   {
       "Resources": {
       }
   }
   ```

1. Within your `project-template.json` file, add a new resource of type `Custom::ResourceTypes`. Give it properties matching the [Resource Type Specification](cloud-canvas-cgf-adding-aws-resources-resource-type-specification.md). A single `Custom::ResourceTypes` entry can hold multiple resource definitions.

1. Set up a uniquely named *lambda-directory-name* directory for your gem like this:

`AWS\project-code\lambda-code\lambda-directory-name\resource_types`

1. Inside your `Resources` block, add a resource keyed by a custom *<lambda-resource-name>* name. Build the *<lambda-resource-definition>* body per the [Resource Type Specification](cloud-canvas-cgf-adding-aws-resources-resource-type-specification.md).

1. Swap the *lambda-directory-name* in the definition for the *lambda-directory-name* you set up.

1. Put the `LambdaConfiguration` field (and optionally the `LambdaTimeout` field) into the top-level `Properties` section of your resource definition. Swap *<lambda-resource-name>* for your *<lambda-resource-name>* in the *<lambda-configuration>* block.

1. To attach a resource definition carrying your own `Custom::`-prefixed type name, carry out the steps below:

1. Declare any role metadata or restrictions for the type through the `PermissionMetadata` field.

1. Point at your service API by way of the `ServiceApi` field.

1. Author a Lambda function that handles `Create`, `Update`, and `Delete` events for the custom resource. Drop the code into your `AWS\project-code\lambda-code\lambda-foldername\resource_types` directory.

1. Attach a `HandlerFunction` field to your resource definition as a dictionary. Inside that dictionary, include the following:
      + Set the `Function` field to the handler name in `Module.Function` form.
      + Should your function need to reach any AWS services, add a `PolicyStatement` field and populate it with the required policy statements.

1. When the ARN can be derived easily from the region, account ID, and resource name fields, set the formatting pattern as the `ArnFormat` field.

1. When the ARN can't be derived easily from the region, account ID, and resource name fields, carry out the steps below:

1. Write a Lambda function tasked with returning the ARN of a resource of your type. Drop the Lambda function into your gem's `AWS\project-code\lambda-code\lambda-directory-name\resource_types` directory. You can reuse the same file as your main handler and simply name the function differently (for example, `arn_handler`.)

1. Attach an `ArnFunction` field to your resource definition as a dictionary. Inside that dictionary, include the following:
         + Set the `Function` field to the handler name in `Module.Function` form.
         + Should your function need to reach any AWS services, add a `PolicyStatement` field and populate it with the required policy statements.

1. Supply any pertinent display information or links through the `DisplayInfo` field.

1. Add a resource of your `Custom::`-prefixed type into your `resource-template.json` file.
