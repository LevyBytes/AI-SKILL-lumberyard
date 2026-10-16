# TwitchApiNotifyBus: TwitchApiNotifyBus, AppAccessTokenNotify, UserAccessTokenNotify

<a id="source-twitchapinotifybus"></a> <a id="source-twitchapinotifybus-1"></a> <a id="source-appaccesstokennotify"></a> <a id="source-useraccesstokennotify"></a>

For every request function on the `TwitchApiRequestBus`, the `TwitchApiNotifyBus` carries a matching handler function, among them the callbacks below that pair with the request functions the TwitchApi Gem defines.

### AppAccessTokenNotify

Notification raised the moment the Twitch app access OAuth token gets set.

**Usage Example**

```
// Event gets broadcast.
TwitchApiNotifyBus::QueueBroadcast(&TwitchApiNotifyBus::Events::AppAccessTokenNotify, rAppAccessToken);

// Event handled in override of TwitchApi::TwitchApiNotifications::AppAccessTokenNotify.
void AppAccessTokenNotify(const AZStd::string& appAccessToken)
{
    // Do something with the app access OAuth token.
}
```

**Parameters**


*token (AZStd::string)*
The Twitch app access OAuth bearer token.

**Return**
No return value.

### UserAccessTokenNotify

Notification raised the moment the Twitch user access OAuth token gets set.

**Usage Example**

```
// Event gets broadcast.
TwitchApiNotifyBus::QueueBroadcast(&TwitchApiNotifyBus::Events::UserAccessTokenNotify, rUserAccessToken);

// Event handled in override of TwitchApi::TwitchApiNotifications::UserAccessTokenNotify.
void UserAccessTokenNotify(const AZStd::string& userAccessToken)
{
    // Do something with the user access OAuth token.
}
```

**Parameters**


*token (AZStd::string)*
The Twitch user access OAuth bearer token.

**Return**
No return value.
