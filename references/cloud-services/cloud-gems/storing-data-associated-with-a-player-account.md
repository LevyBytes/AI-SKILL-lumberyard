# Storing Data Associated with a Player Account: Storing Data Associated with a Player Account, Obtaining Player Account IDs

<a id="source-storing-data-associated-with-a-player-account"></a> <a id="source-storing-data-associated-with-a-player-account-1"></a> <a id="source-obtaining-player-account-ids"></a>

Every player account is assigned a random account ID. Whenever you persist data tied to a player, rely on that ID rather than the identifiers handed out by the Amazon Cognito user and identity pools. The reasons to do so are these:
+ The `PlayerAccounts` table, defined in `dev\Gems\CloudGemPlayerAccount\AWS\resource-template.json`, is what Lumberyard uses to map account IDs onto Amazon Cognito IDs. Keying a player's data to the account ID lets you migrate all of that player's data from one identity to another just by editing the mapping.

+ There's no guarantee a given player keeps the same Amazon Cognito ID on the Amazon Cognito identity pool. A merge of identities, for instance, can change it. Because Amazon Cognito identity pools face the public, nothing stops identities from being merged.

+ Should you set up the `PlayerAccess` identity pool to accept identity providers beyond the Amazon Cognito user pool, the user pool's user name won't apply to players who signed in through a different provider.

+ A user name removed from the Amazon Cognito user pool can be claimed again later. Amazon Cognito user pools are publicly visible, and they place no barrier against a player deleting his or her own user name.

The `PlayerAccounts` table includes a `PlayerName` field to illustrate one way of storing player data on an account. While the Amazon Cognito user pool can hold a range of attributes and could serve to store player data too, that approach is discouraged once you set the `PlayerAccess` identity pool to draw on more than a single identity provider. Under that setup, certain players may have no user in the Amazon Cognito user pool at all.

**Warning**
Never persist data, directly or indirectly, on the server for unauthenticated (guest or anonymous) players identified by an Amazon Cognito ID. Here is why you should avoid storing it:
Anyone who learns the Amazon Cognito ID of an unauthenticated account can seize that identity by attaching it to a user under their own control. Once a device is lost or an identity is taken, its first owner has no path back to the account. For more information on identity pools, see [Identity Pools].

Each time the player signs in and out, the locally stored unauthenticated Amazon Cognito ID is replaced with a fresh one.

Once that local overwrite happens, the player cannot retrieve the old unauthenticated Amazon Cognito ID. While the identity lingers in the identity pool, both it and the data tied to its Amazon Cognito ID are effectively orphaned.

A growing pile of orphaned identities can throw off any attempt to count how many players you actually have.

When a player who used an unauthenticated identity later opens a fresh account, the account ID from that unauthenticated identity is not carried forward into the new one.

### Obtaining Player Account IDs

The techniques below let you fetch player account IDs and account details programmatically.
+ **To get a player's account ID in game** – Invoke `GetPlayerAccount` on the `CloudGemPlayerAccountRequestBus`. That EBus is declared in `dev\Gems\CloudGemPlayerAccount\Code\Include\CloudGemPlayerAccount\CloudGemPlayerAccountBus.h`. You'll find the player's account ID inside the `AccountResultInfo` parameter of `CloudGemPlayerAccountNotificationBusHandler::OnGetPlayerAccountComplete`.

+ **To get the account ID from a Lambda function located behind an API Gateway** – Since Amazon API Gateway hands the Amazon Cognito ID to the Lambda function, that function is able to resolve the account ID. For a fast lookup, turn to the global secondary index `CognitoIdentityIdIndex` on the `PlayerAccounts` table. That `PlayerAccounts` table is defined in `dev\Gems\CloudGemPlayerAccount\AWS\resource-template.json`.

+ **To get the caller's account information without relying on the caller to provide its account ID** – Lean on the request's authentication parameters. The code in `dev\Gems\CloudGemPlayerAccount\AWS\lambda-function-code\api\account.py` shows an example.
