# before_resource_group_updated: before_resource_group_updated

<a id="source-before_resource_group_updated"></a>

Just before a resource group stack update operation starts, the `before_resource_group_updated` hook function runs.

****

| Parameter | Description |
| --- | --- |
| deployment_name | The name of the deployment being updated. |
| resource_group_name | The name of the resource group being updated. |
| resource_group_uploader | An Uploader object usable for pushing up extra data. |
