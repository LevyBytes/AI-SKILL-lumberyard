# Player Identity

<a id="source-player-identity"></a> <a id="source-player-identity-1"></a> <a id="source-anonymous-unauthenticated-player-login"></a> <a id="source-authenticated-player-login"></a> <a id="source-configuring-a-cognito-identity-provider-cognito-user-pool"></a>

Any Lumberyard game that connects to the cloud has to call AWS APIs (whether through the C++ AWS SDK or the AWS flow nodes) under AWS credentials that grant exactly the access it needs. To obtain those credentials, Cloud Canvas turns to an [Amazon Cognito identity pool].

One advantage of an Amazon Cognito identity pool is that it hands each individual player a distinct identity. That identity becomes the key for tying a player to their saved games, high scores, or whatever else you keep in DynamoDB tables, Amazon S3 buckets, or elsewhere. With the Player Account Cloud Gem in play, the identity is further mapped to an account ID you can use in its place.

Both unauthenticated and authenticated identities are supported by Amazon Cognito identity pools. An unauthenticated identity is bound to one device, such as a PC, tablet, or phone, and carries no user name or password.

An authenticated identity, by contrast, is bound to a player's identity as established by an outside identity provider, for example Amazon, Facebook, or Google, or by an Amazon Cognito user pool. That lets Amazon Cognito hand the game one consistent player identity wherever the player plays, so their saved games, high scores, and other data essentially travel with them from one device to the next.

Anonymous (unauthenticated) and authenticated player identities are both supported by Cloud Canvas. Reaching for the Player Account Cloud Gem is the simplest route to authentication. Supporting authenticated identities from other providers is harder and calls for extra setup and code.

### Anonymous (Unauthenticated) Player Login

With Lumberyard version 1.11, what used to be the identity system inside an LmbrAWS CryEngine module (`\dev\Code\CryEngine\CryCommon\LmbrAWS`) was reworked into a `CloudCanvasPlayerIdentityComponent` (`\dev\Gems\CloudGemFramework\vN\Code\Source\PlayerIdentity.*`). That component runs as a required system component supplied by the CloudGemFramework Gem. The following call kicks off the Cloud Canvas client configuration system automatically:

```
EBUS_EVENT_RESULT(appliedConfiguration, CloudGemFramework::CloudCanvasPlayerIdentityBus, ApplyConfiguration)
```

Alternatively, you can use a Cloud Canvas `(AWS):Configuration:ApplyConfiguration` flow node. An anonymous identity that already exists is pulled from the local identities cache. When the cache holds no anonymous identity, the pool issues a fresh one. That identity cache sits in an `.aws/.identities` file inside the user's home directory.

### Authenticated Player Login

Before you can wire up authenticated player identities for your game with Cloud Canvas, you need a grasp of Amazon Cognito's Enhanced (Simplified) Authflow. For information, see the article [Authentication Flow] in the [Amazon Cognito Developer Guide].

Logging in an authenticated player identity is a more involved affair than the anonymous path. For Amazon Cognito user pools, the Player Account Cloud Gem takes care of it. With other providers, the login flow demands extra setup on top of what Cloud Canvas gives you out of the box.

Authenticated player login fires automatically once the Cloud Canvas client configuration system gets initialized by the following call:

```
EBUS_EVENT_RESULT(appliedConfiguration, CloudGemFramework::CloudCanvasPlayerIdentityBus, ApplyConfiguration)
```

Alternatively, the process can occur by using a Cloud Canvas `(AWS):Configuration:ApplyConfiguration` flow node. When the local identities cache already holds an authenticated identity, that identity loads and, if necessary, its access token is renewed using the stored refresh token. With no existing identity present, the system reverts to the anonymous identity for its AWS calls.

You'll find the code behind the authenticated login flow in the `\dev\Gems\CloudGemFramework\vN\Code\Source\Identity` directory. Here is what those files do.
+ **`ResourceManagementLambdaBasedTokenRetrievalStrategy.cpp`** – Implements the token exchange process that calls the `PlayerAccessTokenExchange` Lambda function.

+ **`TokenRetrievingPersistentIdentityProvider.cpp`** – An implementation of the `PersistentCognitoIdentityProvider` interface that is defined in the AWS SDK. The implementation uses `ResourceManagementLambdaBasedTokenRetrievalStrategy` instances to implement the token exchange process.

### Configuring a Cognito Identity Provider (Cognito User Pool)

For attaching Amazon Cognito user pools and tying them to an Amazon Cognito identity pool, Cloud Canvas offers the [Custom::CognitoUserPool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-custom-resources.md#cloud-canvas-custom-resources-cognito-identity-pool) resource. That custom resource is what the [Player Account Cloud Gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/cloud-canvas-cloud-gem-player-account.md) draws on. It additionally exposes an EBus interface, giving you a way to drive the user pool together with the sample level and its in-game menu.
