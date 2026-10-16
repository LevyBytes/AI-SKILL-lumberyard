# deployment release: deployment release

<a id="source-deployment-release"></a>

Sets, displays, or removes the release deployment.

On top of the [Common Arguments](../common-arguments.md), the `deployment release` command takes these arguments:
+ `--set {deployment-name}`

Required. The name of the deployment to mark as the release.
+ `--clear`

Strips the release designation from whichever deployment currently holds it.
+ `--show`

Displays the deployment currently set as the release deployment.


Prerequisites: [common arguments and configuration](../common-arguments.md).
