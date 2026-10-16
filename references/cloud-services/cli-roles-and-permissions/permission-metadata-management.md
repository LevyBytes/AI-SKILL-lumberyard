# Using the Cloud Canvas Command Line to Manage Roles and Permissions

<a id="source-permission-metadata-management"></a> <a id="source-lmbr_aws-permission-add"></a> <a id="source-lmbr_aws-permission-remove"></a> <a id="source-lmbr_aws-permission-list"></a> <a id="source-output-1"></a> <a id="source-role-mapping-metadata-management"></a>

CloudCanvas `[`Permissions` metadata](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/permissions-metadata-for-resource-definitions.md)` attached to resource definitions in the `resource-group-template.json` files is what the permission metadata management commands operate on. As before, after any change made with them you must update the project or deployment access stacks for the change to apply. The permissions for that step are described in [Controlling Access to Resources](../controlling-access-to-resources.md).

### lmbr_aws permission add

Attaches Cloud Canvas `Permissions` metadata to a resource definition within a `resource-group-template.json` file.

****

| Argument | Description |
| --- | --- |
| ‑‑resource‑group <resource‑group‑name> | Required. The name of a resource group. The metadata will be added to a resource definition in that resource group's resource-group-template.json file. |
| ‑‑resource <resource‑name> | Required. The name of the resource definition in the resource-group-template.json file. |
| ‑‑role <abstract‑role‑name> | Required. Identifies the role that is granted the permission. |
| ‑‑action &lt;action&gt; [&lt;action&gt; ...] | Required. The action that is allowed. You can specify more than one action. |
| ‑‑suffix &lt;suffix&gt; [&lt;suffix&gt; ...] | Optional. A string appended to the resource ARN. You can specify more than one suffix. |

### lmbr_aws permission remove

Strips Cloud Canvas `Permissions` metadata off a resource definition within a `resource-group-template.json` file.

****

| Argument | Description |
| --- | --- |
| ‑‑resource‑group <resource‑group‑name> | Required. The name of a resource group. The metadata is removed from a resource definition in the specified resource group's resource-group-template.json file. |
| ‑‑resource <resource‑name> | Required. The name of the resource definition in the resource-group-template.json file. |
| ‑‑role <abstract‑role‑name> | Required. Identifies the roles from which permissions are removed. |
| ‑‑action &lt;action&gt; [&lt;action&gt; ...] | Optional. The action that is removed. You can specify more than one action. If not specified, all permissions for the role are removed. |
| ‑‑suffix &lt;suffix&gt; [&lt;suffix&gt; ...] | Optional. A string appended to the resource ARN, which is removed. You can specify more than one suffix. |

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

The role mapping metadata management commands work on CloudCanvas `RoleMappings` metadata sitting on `AWS::IAM:Role` resource definitions within the `project-template.json` and `deployment-access-template.json` files. Once again, any change you make with them only applies after you update the project or deployment access stacks. The permissions for that are explained in [Controlling Access to Resources](../controlling-access-to-resources.md).


Prerequisites: [owning command, object or section context](assuming-a-role.md).
