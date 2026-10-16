# deployment tags: deployment tags

<a id="source-deployment-tags"></a>

Handles a deployment's tags. Deployment tags name resource group overrides for a deployment.

On top of the [Common Arguments](../common-arguments.md), the `deployment tags` command takes these arguments:
+ `--add` *{tag}* [*{tag}* ...]

Optional. Names the tags to add to a deployment. They're stored in the `lumberyard_version\dev\project_name\AWS\local-project-settings.json` file.
+ `--clear`

Optional. Wipes every tag from a deployment.
+ `--delete` *{tag}* [*{tag}* ...]

Optional. Names the tags to remove from a deployment.
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. The deployment's name.
+ `--list`

Optional. Lists all of a deployment's tags.


Prerequisites: [common arguments and configuration](../common-arguments.md).
