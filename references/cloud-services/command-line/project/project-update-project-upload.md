# project update, project upload: project update, project upload, How `project update` works

<a id="source-project-update-project-upload"></a> <a id="source-how-project-update-works"></a>

Pushes an update to the project's AWS CloudFormation stack. The `project upload` form works as a stand-in for `project update`.

On top of the [Common Arguments](../common-arguments.md), `project update` recognizes the arguments below:
+ `--confirm-aws-usage` or `-C`

Optional. Records your awareness that this command provisions AWS resources you may be billed for and may take actions affecting permissions in your AWS account. Supplying it suppresses that confirmation prompt.
+ `--confirm-resource-deletion`

Optional. When the operation will permanently remove resources, records your acknowledgement and approval. Leave it off and you are asked to confirm that the operation should finish. Supplying it suppresses that confirmation prompt.

##### How `project update` works

Running the project update command carries out these tasks:

1. Sends the [project-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-project-template) file together with a zipped copy of the [project-code subdirectory](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-project-code-subdirectory) contents up to the [Configuration Bucket](../../resource-deployments/configuration-bucket.md).

1. Runs an AWS CloudFormation stack update from the uploaded `project-template.json` file. The Lambda function resources declared by `project-template.json` are built from the `project-code.zip` file.

**Note**
A missing `dev\{game}\AWS\local-project-settings.json` file, or one lacking a valid `ProjectStackId` property, causes the `project update` command to fail.


Prerequisites: [common arguments and configuration](../common-arguments.md).
