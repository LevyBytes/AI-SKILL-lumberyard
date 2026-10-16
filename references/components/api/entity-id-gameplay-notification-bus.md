# EntityIdGameplayNotificationBus (AZ::GameplayNotificationBus<AZ::EntityId>)

<a id="source-entityidgameplaynotificationbus-azgameplaynotificationbus"></a> <a id="source-ongameplayeventaction-3"></a> <a id="source-ongameplayeventfailed-3"></a>

This EBus interface deals with `EntityId`-based gameplay notifications. It's a specialization of the `GameplayNotificationBus`.

### OnGameplayEventAction

Event sent whenever the given `GameplayEventAction` has taken place.

### OnGameplayEventFailed

Event sent whenever the given `GameplayEventAction` has failed.
