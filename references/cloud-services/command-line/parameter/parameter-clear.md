# parameter clear: parameter clear

<a id="source-parameter-clear"></a>

Clears the named parameter configuration for your project. The project has to be initialized (a project stack must already exist) before you can clear parameters.

On top of the [Common Arguments](../common-arguments.md), the `parameter clear` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. Clears the parameter value for the named deployment. *{deployment-name}* can be *, which clears the parameter value applied to every deployment that doesn't override it. Left off, the value is cleared for all deployments, * included.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Optional. Clears the parameter value for the named resource-group. *{resource-group-name}* can be *, which clears the parameter value applied to every resource group that doesn't override it. Left off, the value is cleared for all resource groups, * included.
+ `--parameter {parameter-name}` or `-p {parameter-name}`

Required. The parameter to clear.


Prerequisites: [common arguments and configuration](../common-arguments.md).
