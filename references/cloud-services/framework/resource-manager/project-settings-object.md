# ProjectSettings Object: ProjectSettings Object

<a id="source-projectsettings-object"></a> <a id="source-cloud-gem-framework-resource-manager-hooks-part-2"></a>

The project configuration data kept in the `project-settings.json` file inside the project's Amazon S3 `Configuration` bucket is managed by the `ProjectSettings` object.

****

| Name | Description |
| --- | --- |
| get_deployment(deployment_name) | Hands back the configuration dictionary for the named deployment. That dictionary holds these keys: `DeploymentStackId` – the ARN of the deployment stack. `DeploymentAccessStackId` – the ARN of the deployment access stack. `resource-group` – the deployment's resource group configuration dictionary. For what this value holds, see `get_resource_group_settings`. |
| get_deployments() | Hands back the whole configuration dictionary for deployments, keyed on deployment name. The special deployment name *, holding settings shared by all deployments, may be present. For what the value dictionary holds, see get_deployment. |
| get_project_default_deployment() | Hands back the project's default deployment. |
| get_release_deployment() | Hands back the project's release deployment. |
| get_resource_group_settings(deployment_name) | Hands back a dictionary holding the resource group configuration for the named deployment, keyed on resource group name. The special resource group name `*`, holding settings shared by all resource groups, may be present. Each value is a dictionary carrying this key: `parameter` – a dictionary holding parameter values for the resource group template. |
| remove_deployment(deployment_name) | Drops the configuration for the named deployment. Call save to commit the change. |
| remove_project_default_deployment() | Wipes out the project's default deployment. Call save to commit the change. |
| remove_release_deployment() | Wipes out the project's release deployment. Call save to commit the change. |
| save() | Writes the current configuration out to the Amazon S3 bucket. |
| set_project_default_deployment(deployment_name) | Picks the project's default deployment. Call save to commit the change. |
| set_release_deployment(deployment_name) | Picks the project's release deployment. Call save to commit the change. |



The remaining properties or functions on this object belong to resource manager's internals and shouldn't be used.
