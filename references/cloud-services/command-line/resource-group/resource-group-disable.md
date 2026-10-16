# resource-group disable: resource-group disable

<a id="source-resource-group-disable"></a>

Turns off a resource group so you can debug. This command arrived in Lumberyard 1.11.

On top of the [Common Arguments](../common-arguments.md), `resource-group disable` recognizes the following argument:
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. Names the resource group to disable.

Whenever a cloud gem is turned on for a project, all of its resource groups come on as well. Turning off a resource group has these effects:
+ Resources that the disabled group defines are not built in AWS when a deployment is created.
+ Resources the disabled group previously defined are taken away when a deployment is updated.
+ The group's name is recorded in the project's `local-project-settings.json` file list of disabled resource groups.

**Note**
Before Lumberyard 1.11, the `local-project-settings.json` file tracked which resource groups were *enabled*. Because every resource group of a cloud gem turns on when the gem is enabled, recording only the disabled groups makes them simpler to spot.

In most cases, disabling the cloud gem that supplies a resource group beats disabling the group on its own. For that reason, treat the `resource-group disable` command as a debugging or testing aid only. The `lmbr_aws resource-group enable` command brings a disabled group back.


Prerequisites: [common arguments and configuration](../common-arguments.md).
