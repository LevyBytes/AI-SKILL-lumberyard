# TwitchApiRequestBus: TwitchApiRequestBus, SetApplicationID, SetAppAccessToken

<a id="source-twitchapirequestbus"></a> <a id="source-twitchapirequestbus-1"></a> <a id="source-setapplicationid"></a> <a id="source-setappaccesstoken"></a>

The `TwitchApiRequestBus` carries functions matching their counterparts from the [Twitch API Reference], along with the extra functions below.

### SetApplicationID

Assigns the Twitch application ID. Call it before any other API operation, and only once. This call sends back no notification.

**Usage Example**

```
/*
** Set a string to hold our Twitch Application ID.
*/

AZStd::string applicationId = "0123456789abcdef0123456789";

TwitchApi::TwitchApiRequestBus::Broadcast(&TwitchApiRequests::SetApplicationId, applicationId);
```

**Parameters**


*applicationID (AZStd::string)*
The Twitch application ID that you obtain from Twitch when you create an application.

**Return**
No return value.

### SetAppAccessToken

Assigns the Twitch app access OAuth token. Setting it raises a fresh `AppAccessTokenNotify` event on the `TwitchApiNotifyBus` EBus and invokes `TwitchApi::TwitchApiNotifications::AppAccessTokenNotify()`.

**Usage Example**

```
/*
** Set a string to hold our Twitch app access OAuth bearer token.
*/

AZStd::string appToken = "0123456789abcdef0123456789";

TwitchApi::TwitchApiRequestBus::Broadcast(&TwitchApiRequests::SetAppAccessToken, appToken);
```

**Parameters**


*token (AZStd::string)*
The Twitch app access OAuth bearer token.

**Return**
No return value.

**AppAccessTokenNotify Callback**

*token (`AZStd::string`)*
The Twitch app access OAuth token that was set.
