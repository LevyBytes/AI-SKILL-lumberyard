# project delete: project delete

<a id="source-project-delete"></a>

Tears down the AWS CloudFormation stack that holds the resources for your project. Every deployment belonging to the project has to be removed before the project stack itself can go. Once the project stack is gone, you have to stand up a fresh project stack before AWS CloudFormation resource manager is available for the project again.

On top of the [Common Arguments](../common-arguments.md), `project delete` recognizes the following argument:
+ `--confirm-resource-deletion`

Optional. Records that you accept and approve the permanent removal of resources by the operation. Leave this off and you are asked to confirm that the operation should finish. Supplying it suppresses that confirmation prompt.

Stacks that declare Amazon S3 buckets holding data cannot be removed by AWS CloudFormation. So that project stacks remain deletable, the configuration bucket is given a `DeletionPolicy` of `Retain` in the `project-template.json` file, which keeps AWS CloudFormation from dropping the bucket when the project stack is torn down. Once the project stack is gone, the command empties the configuration bucket of every object and then removes the bucket itself.

**Note**
Check, before running the `project delete` command, that the default AWS credentials in the `~/.aws/credentials` file on your local disk match the ones configured in the Cloud Canvas **Credentials Manager**. A mismatch can keep the project from being deleted cleanly. After a project stack deletion fails, the [Cloud Canvas Cleanup Tool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-administration-aws-resource-cleanup.md#cloud-canvas-administration-aws-resource-cleanup-using-the-cloud-canvas-cleanup-tool) can clear away any leftover resources.


Prerequisites: [common arguments and configuration](../common-arguments.md).
