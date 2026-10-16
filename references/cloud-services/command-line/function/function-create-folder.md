# function create-folder: function create-folder

<a id="source-function-create-folder"></a>

Rebuilds the default function folder for a Lambda function resource.

On top of the [Common Arguments](../common-arguments.md), the `function create-folder` command takes these arguments:
+ `--function {function-name}` or `-f {function-name}`

Required. The logical name of a Lambda function resource.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. A resource group's name.
+ `--force`

Optional. Bypasses the checks for whether the resource exists and what type it is. Use it when building folders for functions not yet created.


Prerequisites: [common arguments and configuration](../common-arguments.md).
