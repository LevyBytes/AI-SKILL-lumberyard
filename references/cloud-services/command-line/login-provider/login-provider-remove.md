# login-provider remove: login-provider remove

<a id="source-login-provider-remove"></a>

Take a player login provider out of the Amazon Cognito identity pool configuration.

On top of the [Common Arguments](../common-arguments.md), the `login-provider remove` command takes this argument:
+ `--provider {provider-name}`

Required. The provider's name.

The `login-provider remove` command writes the configuration into a `/player-access/auth-settings.json` object in the project's configuration bucket, where the `PlayerAccessTokenExchange` Lambda function can read it.
**Note**
After running this command, you have to run `lmbr_aws project upload` so the [PlayerAccessIdentityPool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-deployment-access-template-player-access-identity-pool-resource) configuration picks up the change.


Prerequisites: [common arguments and configuration](../common-arguments.md).
