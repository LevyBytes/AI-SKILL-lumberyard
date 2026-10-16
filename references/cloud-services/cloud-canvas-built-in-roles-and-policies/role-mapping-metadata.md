# Cloud Canvas Built\-In Roles and Policies: Role Mapping Metadata, Default Role Mappings, Implicit Role Mappings

<a id="source-role-mapping-metadata"></a> <a id="source-default-role-mappings"></a> <a id="source-implicit-role-mappings"></a>

The `AbstractRole` property inside the `Permission` metadata object doesn't name the concrete role that ends up with the permission described. Those values have to be mapped onto real IAM roles. That arrangement lets you organize roles however suits your project, and it spares you from having to alter the permissions that individual resource groups define.

Being able to map abstract roles onto real IAM roles matters when a cloud gem is used across several projects or comes from a third party. A cloud gem obtained from a third party may carry roles that differ from the ones your organization uses. (A cloud gem is a [Lumberyard gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gems.md) that relies on the AWS resources defined by a Cloud Canvas Resource Group. For details, see [Cloud Gems](../framework/cloud-gems.md).)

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
| AbstractRole | Required string or list of strings of the form &lt;resource-group-name&gt;.&lt;abstract-role-name&gt;. To match abstract roles defined in any resource group, use * for the &lt;resource-group-name&gt;. To match abstract roles defined only in a specific resource group, use an actual resource group name. |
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

As noted under [Implicit Roles](project-owner.md), role mappings get defined automatically for the implicit roles that Cloud Canvas resources such as `Custom::LambdaConfiguration` create. Such mappings come into play only with permission metadata residing in the same `resource-group-template.json` file as the custom resource that creates the role. Which abstract-role name the permission metadata uses to point at an implicit role hinges on the custom resource type.

****

| **Resource** | **Implicit Role Name** |
| --- | --- |
| Custom::LambdaConfiguration | The name of the Lambda function, as specified by the Function property in the Custom::LambdaConfiguration resource definition. This is also the logical ID of the AWS::Lambda::Function resource. |
| Custom::ServiceApi | The logical ID of the Custom::ServiceApi resource. |


Prerequisites: [owning command, object or section context](built-in-roles.md).
