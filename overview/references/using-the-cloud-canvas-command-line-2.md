# Using The Cloud Canvas Command Line (part 2)

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

Required. The redirect URI to use with your login provider.
+ `--provider-uri {provider-uri}`

Optional. The URI for a generic open ID connect provider. Used only with generic OpenID providers.
+ `--provider-port {provider-port}`

Optional. The port your provider listens on for its API. Used only with generic OpenID providers.
+ `--provider-path {provider-path}`

Optional. The path part of your provider's URI. Used only with generic OpenID providers.

This command writes its configuration into a `player-access/auth-settings.json` object in the project's configuration bucket, where the `PlayerAccessTokenExchange` Lambda function can read it.
**Note**
After running this command, you have to run `project upload` so the [PlayerAccessIdentityPool](cloud-canvas-resource-definitions.md#cloud-canvas-deployment-access-template-player-access-identity-pool-resource) configuration picks up the change.

#### login-provider remove

Take a player login provider out of the Amazon Cognito identity pool configuration.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `login-provider remove` command takes this argument:
+ `--provider {provider-name}`

Required. The provider's name.

The `login-provider remove` command writes the configuration into a `/player-access/auth-settings.json` object in the project's configuration bucket, where the `PlayerAccessTokenExchange` Lambda function can read it.
**Note**
After running this command, you have to run `lmbr_aws project upload` so the [PlayerAccessIdentityPool](cloud-canvas-resource-definitions.md#cloud-canvas-deployment-access-template-player-access-identity-pool-resource) configuration picks up the change.

#### login-provider update

Update a player login provider within the Amazon Cognito identity pool configuration. Login providers let your game's players sign in with their social network identity, such as Facebook, or with their Amazon identity. For more information, see [Controlling Access to Resources](cloud-canvas-setting-access-permissions.md).

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `login-provider update` command takes these arguments:
+ `--provider {provider-name}`

Required. The name of the provider being updated. It has to be `amazon`, `google` or `facebook`, or, for a generic OpenID provider, the name you picked when adding it.
+ `--app-id {application-id}`

Optional. The application ID from your login provider (usually distinct from your client ID).
+ `--client-id {client-id}`

Optional. The unique application client ID for the login provider.
+ `--client-secret {client-secret}`

Optional. The secret key to use with your login provider.
+ `--redirect-uri {redirect-uri}`

Optional. The redirect URI to use with your login provider.
+ `--provider-uri {provider-uri}`

Optional. The URI for a generic open id connect provider. Used solely for generic OpenID providers.
+ `--provider-port {provider-port}`

Optional. The port the provider listens on for its API. Used solely for generic OpenID providers.
+ `--provider-path {provider-path}`

Optional. The path part of the provider's URI. Used solely for generic OpenID providers.

The `login-provider update` command writes its configuration into a `/player-access/auth-settings.json` object in the project's configuration bucket, where the `PlayerAccessTokenExchange` Lambda function can read it.
**Note**
After running this command, you have to run `lmbr_aws project upload` so the [PlayerAccessIdentityPool](cloud-canvas-resource-definitions.md#cloud-canvas-deployment-access-template-player-access-identity-pool-resource) configuration picks up the change.

### `mappings` Commands

The `lmbr_aws mappings` commands handle the mapping of logical to physical resource names within a Cloud Canvas deployment.

#### mappings list

Show how logical resource names map to physical ones.

Example output:

```
Name                                     Type                         Id
---------------------------------------  ---------------------------  ----------------------------------------------------------------
HelloWorld.SayHello                      AWS::Lambda::Function        foo-hw-Development-ZDLXUB7FKR94-HelloWo-SayHello-1FADMFNE5M1CO
PlayerAccessIdentityPool                 Custom::CognitoIdentityPool  us-east-2:108f6d6a-f929-4212-9947-a03269b9582e
PlayerLoginIdentityPool                  Custom::CognitoIdentityPool  us-east-2:3020e175-0ddd-4860-8dad-1db57162cbb2
PlayerAccessTokenExchange  AWS::Lambda::Function        foo-hw-PlayerAccessTokenExchange-1BG6JJ94IZAUV
account_id                               Configuration                <ACCOUNTID>
region                                   Configuration                us-east-2
```

#### mappings update

Refresh the mapping of friendly names to physical resource IDs for the current default deployment or the release deployment.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `mappings update` command takes these arguments:
+ `--release`

Optional. Causes the release mappings to be refreshed. By default, only the mappings used when you launch the game from inside the editor get updated.

The command scans the [resource-template.json](cloud-canvas-resource-definitions.md#cloud-canvas-resource-template) file for `Metadata.CloudCanvas.PlayerAccess` properties on resource definitions. From there it queries AWS CloudFormation to learn what those resources are physically named within whichever deployment is the current default. With `--release` given, the release deployment is queried instead.
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. Writes client and server mapping files for the named deployment into the `\dev\project_name\Config` directory, using the form `{deployment_name}.player.awsLogicalMappings.json` and `{deployment_name}.server.awsLogicalMappings.json`. The `{deployment-name}` argument is required and case-sensitive.

When you run a game launcher like the one at `dev\Bin64vcNNN\CloudGemSamplesLauncher.exe`, you can pass the `-cc_override_resource_map {mappings-name}` argument to select the mapping. For more information, see [Selecting a Deployment with a PC Launcher](cloud-canvas-testing-different-mappings.md#cloud-canvas-testing-different-mappings-selecting-a-deployment-pc-launcher).

### `parameter` Commands

The `lmbr_aws parameter` commands handle parameters for Cloud Canvas deployments and resource groups.

#### parameter clear

Clears the named parameter configuration for your project. The project has to be initialized (a project stack must already exist) before you can clear parameters.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `parameter clear` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Optional. Clears the parameter value for the named deployment. *{deployment-name}* can be *, which clears the parameter value applied to every deployment that doesn't override it. Left off, the value is cleared for all deployments, * included.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Optional. Clears the parameter value for the named resource-group. *{resource-group-name}* can be *, which clears the parameter value applied to every resource group that doesn't override it. Left off, the value is cleared for all resource groups, * included.
+ `--parameter {parameter-name}` or `-p {parameter-name}`

Required. The parameter to clear.

#### parameter list

Lists the parameters currently set for your project. The project has to be initialized (a project stack must already exist) before you can list parameters.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `parameter list` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Required. Narrows the list to the named deployment. *{deployment-name}* can be *, which lists parameters that apply across all deployments.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. Narrows the list to the named resource group. *{resource-group-name}* can be *, which lists parameters that apply across all resource groups.
+ `--parameter {parameter-name}` or `-p {parameter-name}`

Optional. Narrows the list to the named parameter.

#### parameter set

Sets parameter configuration for your project. The project has to be initialized (a project stack must already exist) before you can set parameters.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `parameter set` command takes these arguments:
+ `--deployment {deployment-name}` or `-d {deployment-name}`

Required. Sets the parameter value for the named deployment. *{deployment-name}* can be *, which applies the parameter value to every deployment that doesn't override it.
+ `--resource-group {resource-group-name}` or `-r {resource-group-name}`

Required. Sets the parameter value for the named resource group. *{resource-group-name}* can be *, which applies the parameter value to every resource group that doesn't override it.
+ `--parameter {parameter-name}` or `-p {parameter-name}`

Required. Names the parameter whose value is being set.
+ `--value {parameter-value}` or `-v {parameter-value}`

Required. Names the value to set.

### `profile` Commands

The `lmbr_aws profile` commands handle the AWS profiles you rely on for Cloud Canvas.

#### profile add

Add an AWS profile into the AWS command line tool configuration.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `profile add` command takes these arguments:
+ `--aws-access-key{accesskey}`

Required. The AWS access key tied to the added profile.
+ `--aws-secret-key{secretkey}`

Required. The AWS secret key tied to the added profile.
+ `--profile {profile-name}` or `-P {profile-name}`

Required. The name of the AWS profile to add.
+ `--make-default`

Optional. Make the freshly added profile the default one.

#### profile default

Set, clear, or display the default AWS profile. The `profile default` command edits the `DefaultProfile` section of the `[user\-settings\.json](cloud-canvas-resource-definitions.md#cloud-canvas-user-settings)` file. Starting with Lumberyard 1.15, the [Cloud Canvas cleanup tool](cloud-canvas-administration-aws-resource-cleanup.md#cloud-canvas-administration-aws-resource-cleanup-tool) reads this setting to decide which AWS profile to use.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `profile default` command takes these arguments:
+ `--set {profile-name}`

Optional. Point the default for the current deployment at the AWS profile name you provide.
+ `--clear`

Optional. Clear the default profile.
+ `--show`

Optional. Display the default profile.

#### profile list

List the AWS profiles that have been set up.

#### profile remove

Take an AWS profile out of the AWS command line configuration.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `profile remove` command takes this argument:
+ `--profile {profile-name}` or `-P {profile-name}`

Required. The name of the AWS profile to remove.

#### profile rename

Rename an AWS profile within the AWS command line tool configuration.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `profile rename` command takes these arguments:
+ `--old {old-profile-name}`

Required. The name of the AWS profile to change.
+ `--new {new-profile-name}`

Required. The new name for the AWS profile.

#### profile update

Update an AWS profile.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `profile update` command takes these arguments:
+ `--aws-access-key{accesskey}`

Optional. The AWS access key tied to the updated profile. By default the profile's AWS access key is left unchanged.
+ `--aws-secret-key{secretkey}`

Optional. The AWS secret key tied to the updated profile. By default the profile's AWS secret key is left unchanged.
+ `--profile {profilename}` or `-P {profile-name}`

Required. The name of the AWS profile to update.

**Note**
To turn an existing profile into the default, use the [profile default --set *{profile-name}*](#cloud-canvas-command-line-profile-default) command.

### `project` Commands

The `lmbr_aws project` commands handle Cloud Canvas projects in Lumberyard.

#### project create

Stand up Cloud Canvas resource management for a Lumberyard project. That means laying down a set of default [Resource Definitions](cloud-canvas-resource-definitions.md) in the `dev\game\AWS` directory plus an AWS CloudFormation stack that holds whatever resources the resource manager draws on when administering your game's resources.

On top of the [Common Arguments](#cloud-canvas-command-line-common-arguments), the `project create` command takes these arguments:
+ `--stack-name {stack-name}`

Optional. The name given to the project's AWS CloudFormation stack. Defaults to the name of the *{game}* directory.
+ `--confirm-aws-usage` or `-C`

Optional. Acknowledges that this command will create AWS resources you might be billed for and may take actions that affect permissions in your AWS account. Supply this argument to turn off the related confirmation prompt.
+ `--files-only`

Optional. Writes the default configuration data into the `{game}\AWS` directory and quits. That directory must either be empty or not exist.
+ `--region {region}`

Required. The AWS region the project stack will be created in.
**Note**
The `region` argument works only with the `project create` and `resource-importer list-importable-resources` commands. To override the AWS region by hand in other `lmbr_aws` commands, use `--region-override`.
+ `--admin-roles`

Optional. Creates the `ProjectOwner` and `ProjectAdmin` roles. The default is to create these roles unless `--no-admin-roles` is used. For more about these roles, see [Cloud Canvas Built-In Roles and Policies](cloud-canvas-built-in-roles-and-policies.md).
+ `--no-admin-roles`

Optional. Skips creating the `ProjectOwner` and `ProjectAdmin` roles. Recommended unless you actually need those roles.

##### How `project create` Works

These are the tasks the `project create` command carries out:

****

1. Builds the project's AWS CloudFormation stack from a bootstrap template that defines nothing but the [Configuration Bucket](cloud-canvas-resource-deployments.md#cloud-canvas-configuration-bucket) resource.

1. Uploads the [project-template.json](cloud-canvas-resource-definitions.md#cloud-canvas-project-template) file along with a zipped copy of the [project-code subdirectory](cloud-canvas-resource-definitions.md#cloud-canvas-project-code-subdirectory) into the [Configuration Bucket](cloud-canvas-resource-deployments.md#cloud-canvas-configuration-bucket).

1. Uses that uploaded `project-template.json` file to run an AWS CloudFormation stack update. The `project-code.zip` file supplies the Lambda function resources the `project-template.json` file defines.

**Note**
When the `{root}\{game}\AWS` directory is empty or missing, `project create` makes the directory if needed and copies the contents of the `dev\Tools\lmbr_aws\AWSResourceManager\default-project-content` directory into it.
Where a stack carrying the chosen name is already present under the configured AWS account plus region, `project create` fails. Should that occur, supply the `--stack` argument so the project stack ends up with a different name.
`project create` fails when the `dev\{game}\AWS\local-project-settings.json` file holds a non-empty `ProjectStackId` property. At first the `ProjectStackId` property isn't there in `local-project-settings.json`. Once the project stack is built in step 1, the `ProjectStackId` property is written into the file and holds the project's AWS CloudFormation stack ID.
Should the stack update in step 2 fail on its first try, retry with the `project upload` command.

#### project create-extension-template
