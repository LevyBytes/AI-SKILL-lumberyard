# parameter list: parameter list

<a id="source-parameter-list"></a>

Lists the parameters currently set for your project. The project has to be initialized (a project stack must already exist) before you can list parameters.

On top of the [Common Arguments](../common-arguments.md), the `parameter list` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Required. Narrows the list to the named deployment. *{deployment-name}* can be *, which lists parameters that apply across all deployments.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. Narrows the list to the named resource group. *{resource-group-name}* can be *, which lists parameters that apply across all resource groups.
+ `--parameter {parameter-name}` or `-p {parameter-name}`

Optional. Narrows the list to the named parameter.


Prerequisites: [common arguments and configuration](../common-arguments.md).
