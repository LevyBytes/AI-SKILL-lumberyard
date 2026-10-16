# function upload-code: function upload-code

<a id="source-function-upload-code"></a>

Refreshes Lambda functions for a deployment or project.

On top of the [Common Arguments](../common-arguments.md), the `function upload-code` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. The name of a deployment to update. Give neither this nor `--project` and the default deployment is updated. Give `--project` and `--deployment` is ignored.
+ `--function {function-name}`

Optional. The name of the Lambda function to update. Left off, every Lambda function in the resource group is updated.
+ `--keep`

Optional. Hold onto the generated `.zip` file rather than deleting it once it's uploaded.
+ `--project`

Optional. Updates the project. Takes precedence over `--deployment`.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Optional. The name of a resource group holding the function to update.


Prerequisites: [common arguments and configuration](../common-arguments.md).
