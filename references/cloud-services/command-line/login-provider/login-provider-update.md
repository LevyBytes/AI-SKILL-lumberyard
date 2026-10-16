# login-provider update: login-provider update

<a id="source-login-provider-update"></a>

Update a player login provider within the Amazon Cognito identity pool configuration. Login providers let your game's players sign in with their social network identity, such as Facebook, or with their Amazon identity. For more information, see [Controlling Access to Resources](../../controlling-access-to-resources.md).

On top of the [Common Arguments](../common-arguments.md), the `login-provider update` command takes these arguments:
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
After running this command, you have to run `lmbr_aws project upload` so the [PlayerAccessIdentityPool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-deployment-access-template-player-access-identity-pool-resource) configuration picks up the change.


Prerequisites: [common arguments and configuration](../common-arguments.md).
