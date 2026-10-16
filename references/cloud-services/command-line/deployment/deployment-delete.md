# deployment delete: deployment delete

<a id="source-deployment-delete"></a>

Remove a full, self-standing copy of every resource the Lumberyard project requires.

On top of the [Common Arguments](../common-arguments.md), the `deployment delete` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Required. The name of the deployment to delete.
+ `--confirm-resource-deletion`

Optional. Acknowledges that the command will permanently remove the resources for the named deployment. Leave it off and you'll get a confirmation prompt.

**Note**
AWS CloudFormation can't delete stacks defining Amazon S3 buckets that still hold data. So that project stacks can be deleted, the `project-template.json` file gives the configuration bucket a `DeletionPolicy` of `Retain`. That keeps AWS CloudFormation from deleting the bucket when the project stack goes. Once the project stack is gone, the command empties the configuration bucket of all objects and then deletes the bucket.


Prerequisites: [common arguments and configuration](../common-arguments.md).
