# deployment update, deployment upload, deployment upload-resources: deployment update, deployment upload, deployment upload-resources

<a id="source-deployment-update-deployment-upload-deployment-upload-resources"></a>

Updates a deployment. You can run `deployment upload` or `deployment upload-resources` in place of `deployment update`.

On top of the [Common Arguments](../common-arguments.md), the `deployment update` command takes these arguments:
+ `--confirm-aws-usage` or `-C`

Optional. Acknowledges that this command creates AWS resources you might be billed for and may take actions that affect permissions in your AWS account. Supply this argument to turn off the related confirmation prompt.
+ `--confirm-resource-deletion`

Optional. When the operation will delete resources for good, confirms your acknowledgement and approval. Leave it off and you'll be asked to confirm before the operation completes. Supply this argument to turn off the related confirmation prompt.
+ `--confirm-security-change`

Optional. Acknowledges that this command may make security-related changes. Supply this argument to turn off the related confirmation prompt.
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. The name of the deployment to update. Left off, the default deployment is updated.


Prerequisites: [common arguments and configuration](../common-arguments.md).
