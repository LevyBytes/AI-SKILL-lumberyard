# deployment create: deployment create

<a id="source-deployment-create"></a>

Build a full, self-standing copy of every resource the Lumberyard project requires.

On top of the [Common Arguments](../common-arguments.md), the `deployment create` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Required. The name of the deployment to create.
+ `--confirm-aws-usage` or `-C`

Optional. Acknowledges that `deployment create` will create AWS resources you might be billed for and may take actions that affect permissions in your AWS account. Supply this argument to turn off the related confirmation prompt.


Prerequisites: [common arguments and configuration](../common-arguments.md).
