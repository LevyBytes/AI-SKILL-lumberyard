# project update-framework-version: project update-framework-version

<a id="source-project-update-framework-version"></a>

Bumps a project's Cloud Gem framework version.

On top of the [Common Arguments](../common-arguments.md), `project update-code` recognizes the arguments below:
+ `--confirm-aws-usage` or `-C`

Optional. Records your awareness that the `deployment create` command provisions AWS resources you may be billed for and may take actions affecting permissions in your AWS account. Supplying it suppresses that confirmation prompt.
+ `--confirm-resource-deletion`

Optional. Acknowledges that the resources belonging to the named deployment will be permanently removed by the command. Leave it off and a confirmation prompt appears.
+ `--confirm-security-change`

Optional. Records your awareness that this command may apply security-related changes. Supplying it suppresses that confirmation prompt.

To learn more, refer to [Applying Framework Updates to a Project](../../framework/cloud-gem-framework-and-resource-manager-versioning/versioning-convention.md).


Prerequisites: [common arguments and configuration](../common-arguments.md).
