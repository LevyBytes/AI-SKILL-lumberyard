# resource-group list-resources: resource-group list-resources

<a id="source-resource-group-list-resources"></a>

Shows every resource tied to the project.

On top of the [Common Arguments](../common-arguments.md), the `resource-group list-resources` command recognizes the arguments below:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. Names the deployment whose resources should be listed. Omit it and all of the project's resources are listed.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Optional. Names the resource group whose resources should be listed. When you give this, `deployment` is required as well. Omit it and every deployment or project resource is listed.


Prerequisites: [common arguments and configuration](../common-arguments.md).
