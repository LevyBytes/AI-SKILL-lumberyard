# TwitchApiNotifyBus: UserIdNotify

<a id="source-useridnotify"></a>

Notification raised the moment the Twitch user ID gets set.

**Usage Example**

```
// Event gets broadcast.
TwitchApiNotifyBus::QueueBroadcast(&TwitchApiNotifyBus::Events::UserIdNotify, rUserId);

// Event handled in override of TwitchApi::TwitchApiNotifications::UserIdNotify.
void UserIdNotify(const AZStd::string& userId)
{
    // Do something with the user ID.
}
```

**Parameters**


*userId (AZStd::string)*
The Twitch User ID.

**Return**
No return value.


Prerequisites: [owning command, object or section context](app-access-token-notify.md).
