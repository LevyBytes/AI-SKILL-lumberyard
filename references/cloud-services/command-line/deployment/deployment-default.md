# deployment default: deployment default

<a id="source-deployment-default"></a>

Set or display the default user and project deployments.

On top of the [Common Arguments](../common-arguments.md), the `deployment default` command takes these arguments:
+ `--set {deployment}`

Optional. Points the default at the deployment name you provide.
+ `--clear`

Optional. Clears the defaults.
+ `--show`

Optional. Displays the defaults.
+ `--project`

Optional. Applies `--set` and `--clear` to the project default rather than the user default. Disregarded for `--show`.

You may use only one of `--set`, `--clear`, and `--show` at a time.

When `--set` or `--clear` is given, the command rewrites the `{root}\user\AWS\user-settings.json` file. With `--project` supplied, the `{root}\{game}\AWS\project-settings.json` file is rewritten instead.


Prerequisites: [common arguments and configuration](../common-arguments.md).
