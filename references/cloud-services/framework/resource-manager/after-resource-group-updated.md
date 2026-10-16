# after_resource_group_updated: after_resource_group_updated

<a id="source-after_resource_group_updated"></a>

Once a resource group stack update operation wraps up successfully, the `after_resource_group_updated` hook function runs.

****

| Parameter | Description |
| --- | --- |
| deployment_name | The name of the deployment that got updated. |
| resource_group_name | The name of the resource group that got updated. |
| resource_group_uploader | An Uploader object available for pushing up extra data. |
