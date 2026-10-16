# TwitchApiRequestBus: SetUserAccessToken, SetUserId, GetApplicationId

<a id="source-setuseraccesstoken"></a> <a id="source-setuserid"></a> <a id="source-getapplicationid"></a>

Assigns the Twitch user access OAuth token. Setting it raises a fresh `UserAccessTokenNotify` event on the `TwitchApiNotifyBus` EBus and invokes `TwitchApi::TwitchApiNotifications::UserAccessTokenNotify()`.

**Usage Example**

```
/*
** Set a string to hold our Twitch user access OAuth bearer token.
*/

AZStd::string userToken = "0123456789abcdef0123456789";

TwitchApi::TwitchApiRequestBus::Broadcast(&TwitchApiRequests::SetUserAccessToken, userToken);
```

**Parameters**


*token (AZStd::string)*
The Twitch user access OAuth bearer token.

**Return**
No return value.UserAccessTokenNotify Callback

*token (`AZStd::string`)*
The Twitch user access OAuth token that was set.

### SetUserId

Assigns the Twitch user ID. Setting it raises a fresh `UserIdNotify` event on the `TwitchApiNotifyBus` EBus and invokes `TwitchApi::TwitchApiNotifications::UserIdNotify()`.

**Usage Example**

```
/*
** Set a string to hold our Twitch user ID.
*/

AZStd::string userId = "0123456789abcdef0123456789";

TwitchApi::TwitchApiRequestBus::Broadcast(&TwitchApiRequests::SetUserId, userId);
```

**Parameters**


*userId (AZStd::string)*
The Twitch User ID. This can be obtained from Twitch by querying a user name.

**Return**
No return value.UserIdNotify Callback

*userID (`AZStd::string`)*
The user ID that was set.

### GetApplicationId

Retrieves the cached Twitch application Id. No notification comes from this call.

**Usage Example**

```
/*
** Get our Twitch Application ID.
*/

AZStd::string applicationId;

TwitchApi::TwitchApiRequestBus::BroadcastResult(applicationId, &TwitchApiRequests::GetApplicationId);
```

**Parameters**
No parameters.

**Return**

*applicationId (AZStd::string)*
The Twitch application ID. This is obtained from Twitch when you create the application.


Prerequisites: [owning command, object or section context](set-application-id.md).
