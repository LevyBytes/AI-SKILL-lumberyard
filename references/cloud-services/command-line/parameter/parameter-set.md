# parameter set: parameter set

<a id="source-parameter-set"></a>

Sets parameter configuration for your project. The project has to be initialized (a project stack must already exist) before you can set parameters.

On top of the [Common Arguments](../common-arguments.md), the `parameter set` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Required. Sets the parameter value for the named deployment. *{deployment-name}* can be *, which applies the parameter value to every deployment that doesn't override it.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. Sets the parameter value for the named resource group. *{resource-group-name}* can be *, which applies the parameter value to every resource group that doesn't override it.
+ `--parameter {parameter-name}` or `-p {parameter-name}`

Required. Names the parameter whose value is being set.
+ `--value {parameter-value}` or `-v {parameter-value}`

Required. Names the value to set.


Prerequisites: [common arguments and configuration](../common-arguments.md).
