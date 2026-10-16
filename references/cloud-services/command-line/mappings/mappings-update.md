# mappings update: mappings update

<a id="source-mappings-update"></a>

Refresh the mapping of friendly names to physical resource IDs for the current default deployment or the release deployment.

On top of the [Common Arguments](../common-arguments.md), the `mappings update` command takes these arguments:
+ `--release`

Optional. Causes the release mappings to be refreshed. By default, only the mappings used when you launch the game from inside the editor get updated.

The command scans the [resource-template.json](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-resource-template) file for `Metadata.CloudCanvas.PlayerAccess` properties on resource definitions. From there it queries AWS CloudFormation to learn what those resources are physically named within whichever deployment is the current default. With `--release` given, the release deployment is queried instead.
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. Writes client and server mapping files for the named deployment into the `\dev\project_name\Config` directory, using the form `{deployment_name}.player.awsLogicalMappings.json` and `{deployment_name}.server.awsLogicalMappings.json`. The `{deployment-name}` argument is required and case-sensitive.

When you run a game launcher like the one at `dev\Bin64vcNNN\CloudGemSamplesLauncher.exe`, you can pass the `-cc_override_resource_map {mappings-name}` argument to select the mapping. For more information, see [Selecting a Deployment with a PC Launcher](../../testing-different-mappings.md).


Prerequisites: [common arguments and configuration](../common-arguments.md).
