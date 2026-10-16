# Command Reorganization

<a id="source-command-reorganization-cloud-canvas-gameplay-design-and-engineering-guide-using-resource-manager-in-game-design-deleting-cloud-canvas-deployments-and-their-resources-"></a> <a id="source-overview"></a> <a id="source-command-reorganization"></a> <a id="source-command-reorganization-1"></a> <a id="source-argument-aliases"></a>

With Lumberyard 1.9, the set of commands the `lmbr_aws` command line tool offers was rearranged. The old commands keep working but could be dropped in a later release.

The table below maps each old command onto its replacement. A handful of single commands were broken into two or more for clarity and convenience, which is noted where it happens. Details on the commands appear in [Using the Cloud Canvas Command Line](command-line/using-the-cloud-canvas-command-line.md).

****

| Previous Command | New Command |
| --- | --- |
| add-login-provider | login-provider add |
| add-profile | profile add |
| add-resource-group | resource-group add |
| clear-parameter | parameter clear |
| create-deployment | deployment create |
| create-project-stack | project create |
| default-deployment | deployment default |
| default-profile | profile default |
| delete-deployment | deployment delete |
| delete-project-stack | project delete |
| get-function-log | function get-log |
| import-resource | resource-importer import-resource |
| list-deployments | deployment list |
| list-importable-resources | resource-importer list-importable-resources |
| list-mappings | mappings list |
| list-parameters | parameter list |
| list-profiles | profile list |
| list-resource-groups | resource-group list |
| list-resources | `project list-resources` `deployment list-resources` `resource-group list-resources` The `list-resources` command supported `--deployment` and `--resource-group` arguments. The `project list-resources` command matches `list-resources` run without the `--deployment` and `--resource-group` arguments. The `deployment list-resources` command matches `list-resources` run with only the `--deployment` argument. The `resource-group list-resources` command matches `list-resources` run with both the `--deployment` and `--resource-group` arguments. |
| protect-deployment | deployment protect |
| release-deployment | deployment release |
| remove-login-provider | login-provider remove |
| remove-profile | profile remove |
| remove-resource-group | resource-group remove |
| rename-profile | profile rename |
| set-parameter | parameter set |
| update-deployment-access-stack | deployment update-access |
| update-login-provider | login-provider update |
| update-mappings | mappings update |
| update-profile | profile update |
| update-project-code | project update-code |
| update-project-stack | project upload You can use `project update` instead of `project upload`. |
| upload-lambda-code | function upload-code |
| upload-resources | `deployment upload` `resource-group upload ` The `upload-resources` command supported a `--resource-group` argument. The `deployment upload` command matches `upload-resources` run without the `--resource-group` argument. The `resource-group upload` command matches `upload-resources` run with the `--resource-group` argument. You can use `deployment update` and `resource-group update` instead of `deployment upload` and `resource-group upload`. |

### Argument Aliases

For convenience, the following common arguments picked up aliases.

****

| Argument | Alias Equivalent |
| --- | --- |
| --assume-role | -R |
| --confirm-aws-usage | -C |
| --deployment | -d |
| --function | -f |
| --log-stream-name | -l |
| --parameter | -p |
| --profile | -P |
| --resource-group | -r |
| --value | -v |
