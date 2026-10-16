# Using the Cloud Canvas Command Line to Manage Roles and Permissions

<a id="source-lmbr_aws-role-mapping-add"></a> <a id="source-lmbr_aws-role-mapping-remove"></a> <a id="source-lmbr_aws-role-mapping-list"></a> <a id="source-output-2"></a>

Attaches Cloud Canvas `RoleMappings` metadata to an AWS IAM role definition within the `project-template.json` or `deployment-access-template.json` file.

****

| Argument | Description |
| --- | --- |
| ‑‑role <role‑name> | Required. The name of the role resource definition. |
| ‑‑pattern <abstract‑role‑pattern> | Identifies the abstract roles mapped to the role. Has the form &lt;resource-group-name&gt;.&lt;abstract-role-name&gt;, where &lt;resource-group-name&gt; can be *. |
| ‑‑allow | Either --allow or --deny must be specified. Indicates that the permissions requested for the abstract role are allowed. |
| ‑‑deny | Either --allow or --deny must be specified. Indicates that the permissions requested for the abstract role are denied. |
| ‑‑project | Optional. Indicates that the role definition is in the project-template.json file. The default is for the role definition to be in the deployment-access-template.json file. |

### lmbr_aws role-mapping remove

Deletes an AWS IAM role resource definition out of the `project-template.json file` or `deployment-access-template.json` file.

****

| Argument | Description |
| --- | --- |
| ‑‑role <role‑name> | Required. The name of the role resource definition. |
| ‑‑pattern <abstract‑role‑pattern> | Identifies the abstract roles mapped to the role. Has the form &lt;resource-group-name&gt;.&lt;abstract-role-name&gt;, where &lt;resource-group-name&gt; can be *. |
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


Prerequisites: [owning command, object or section context](assuming-a-role.md).
