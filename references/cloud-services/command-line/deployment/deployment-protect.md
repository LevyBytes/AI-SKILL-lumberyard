# deployment protect: deployment protect

<a id="source-deployment-protect"></a>

Flags a deployment as protected and warns whenever a user (say, a game developer, programmer, or tester) tries to point a development game client at live resources. For more information, see [Using Protected Deployments ](../../using-protected-deployments.md).

On top of the [Common Arguments](../common-arguments.md), the `deployment protect` command takes these arguments:
+ `--set {deployment-name}`

Optional. Marks the deployment as protected.
+ `--clear {deployment-name}`

Optional. Marks the deployment as not protected.
+ `--show`

Optional. Lists which deployments are protected right now.
**Note**
To see the protected status of deployments, you can also turn to either the [deployment list](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-deployment-list) or [mappings list](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-command-line.md#cloud-canvas-command-line-mappings-list) command.


Prerequisites: [common arguments and configuration](../common-arguments.md).
