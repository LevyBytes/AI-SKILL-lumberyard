# TwitchApiRequestBus: GetAppAccessToken, GetUserAccessToken, GetUserId

<a id="source-getappaccesstoken"></a> <a id="source-getuseraccesstoken"></a> <a id="source-getuserid"></a>

Retrieves the cached Twitch app access OAuth token. No notification comes from this call.

**Usage Example**

```
/*
** Get the Twitch app access OAuth bearer token.
*/

AZStd::string oAuthToken;

TwitchApi::TwitchApiRequestBus::BroadcastResult(oAuthToken, &TwitchApiRequests::GetAppAccessToken);
```

**Parameters**
No parameters.

**Return**

*oAuthToken (AZStd::string)*
The Twitch app access OAuth bearer token.

### GetUserAccessToken

Retrieves the cached Twitch user access OAuth token. No notification comes from this call.

**Usage Example**

```
/*
** Get the Twitch user access OAuth bearer token.
*/

AZStd::string oAuthToken;

TwitchApi::TwitchApiRequestBus::BroadcastResult(oAuthToken, &TwitchApiRequests::GetUserAccessToken);
```

**Parameters**
No parameters.

**Return**

*oAuthToken (AZStd::string)*
The Twitch user access OAuth bearer token.

### GetUserId

Retrieves the cached Twitch user ID. No notification comes from this call.

**Usage Example**

```
/*
** Get the Twitch user ID.
*/

AZStd::string userId;

TwitchApi::TwitchApiRequestBus::BroadcastResult(userId, &TwitchApiRequests::GetUserId);
```

**Parameters**
No parameters.

**Return**

*userId (AZStd::string)*
The Twitch user ID.


Prerequisites: [owning command, object or section context](set-application-id.md).
