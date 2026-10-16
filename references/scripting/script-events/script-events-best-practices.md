# Script Events Best Practices

<a id="source-script-events-best-practices"></a> <a id="source-script-events-best-practices-1"></a> <a id="source-ensure-entities-are-activated-before-events-are-sent"></a> <a id="source-be-aware-of-script-event-asset-versioning"></a> <a id="source-prefer-script-events-over-the-gameplay-notification-bus-system"></a> <a id="source-migrating-to-script-events"></a>

A handful of recommended approaches for working with script events follow.

### Ensure Entities are Activated Before Events are Sent

Firing events while entities are still activating can lead to results you didn't intend. Since there's no guaranteed order in which entities activate, an event sent mid-activation may never reach some of the entities that were supposed to handle it. Two events that fall foul of this ordering trap particularly often are **On Graph Start** along with **On Entity Activated**.

A reliable fix is to queue the message on the tick bus, which gives every entity that needs to listen for a given script event time to be ready before it arrives. In Script Canvas, one way to do this is to wire the **On Graph Start** node into a **Tick Delay** node. That delay buys enough time for every entity that might be connected to the script event to be in place when the message goes out.

### Be Aware of Script Event Asset Versioning

Since Script Events are assets you create yourself, trouble can arise when one that's already referenced by existing scripts or Script Canvas graphs gets changed.

**Note**
Script Canvas does validate Script Event versions for you. Edit a Script Event asset and Script Canvas refreshes the Script Event nodes pointing at it. Opening a graph that contains a modified Script Event flags the graph as modified; save the graph to bring its Script Event nodes up to the newest version.

### Prefer Script Events Over the Gameplay Notification Bus System

Set against the gameplay bus system, script events come out ahead on several counts. They:
+ Run off data rather than hand-coded wiring.
+ Cover a broader set of data types.
+ Cost you less upkeep over time.
+ Work equally well from Script Canvas and from Lua.

For all those reasons, script events are meant to replace the gameplay notification bus system, along with the related `GameplayNotificationBus` classes listed here:
+ `GameplayNotificationBus`
+ `GameplayNotificationId`
+ `BehaviorGameplayNotificationBusHandler`
+ `GameplayEventHandlerNode` (Legacy)

### Migrating to Script Events

Already relying on `GameplayNotificationBus` in your project? It can be reworked to run on script events.

**To move a project off `GameplayNotificationBus` and onto script events**

1. Build a fresh Script Event that handles the event messaging you need.

1. Track down which Script Canvas graphs or Lua scripts make use of `GameplayNotificationBus`.

1. Wherever the nodes or code lean on `GameplayNotificationBus`, replace them with a Script Event **Send** or a Script Event **Receive** instead.
