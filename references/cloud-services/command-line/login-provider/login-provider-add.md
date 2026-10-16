# login-provider add: login-provider add

<a id="source-login-provider-add"></a> <a id="source-using-the-cloud-canvas-command-line-part-2"></a>

Add a player login provider into the Amazon Cognito identity pool configuration. Login providers let your game's players sign in with their social network identity, such as Facebook, or with their Amazon identity. For more information, see [Controlling Access to Resources](../../controlling-access-to-resources.md).

On top of the [Common Arguments](../common-arguments.md), the `login-provider add` command takes these arguments:
+ `--provider {provider-name}`

Required. The provider's name. It has to be `amazon`, `google` or `facebook`, or, for a generic OpenID provider, a name of your choosing.
+ `--app-id {application-id}`

Required. The application id from your login provider (usually distinct from your client ID).
+ `--client-id {client-id}`

Required. The unique application client ID for the login provider.
+ `--client-secret {client-secret}`

Required. The secret key to use with your login provider.
+ `--redirect-uri {redirect-uri}`



Required. The redirect URI to use with your login provider.
+ `--provider-uri {provider-uri}`

Optional. The URI for a generic open ID connect provider. Used only with generic OpenID providers.
+ `--provider-port {provider-port}`

Optional. The port your provider listens on for its API. Used only with generic OpenID providers.
+ `--provider-path {provider-path}`

Optional. The path part of your provider's URI. Used only with generic OpenID providers.

This command writes its configuration into a `player-access/auth-settings.json` object in the project's configuration bucket, where the `PlayerAccessTokenExchange` Lambda function can read it.
**Note**
After running this command, you have to run `project upload` so the [PlayerAccessIdentityPool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-resource-definitions.md#cloud-canvas-deployment-access-template-player-access-identity-pool-resource) configuration picks up the change.


Prerequisites: [common arguments and configuration](../common-arguments.md).
