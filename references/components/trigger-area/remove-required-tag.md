# Trigger Area: RemoveRequiredTag, AddExcludedTag, RemoveExcludedTag, EBus Notification Bus Interface

<a id="source-removerequiredtag"></a> <a id="source-addexcludedtag"></a> <a id="source-removeexcludedtag"></a> <a id="source-ebus-notification-bus-interface"></a>

Drops a required tag from this component's activation filtering criteria. The trigger is reevaluated as a result, and any entities inside that no longer meet the tag criteria are ejected.

**Parameters**
const `Tag&`
`requiredTag` – *Tag to be removed*

**Return**
None

**Scriptable**
Yes

### AddExcludedTag

Adds an excluded tag to this component's activation filtering criteria. The trigger is reevaluated as a result, and any entities inside that no longer meet the tag criteria are ejected.

**Parameters**
const `Tag&`
`excludedTag` – *Tag to be added*

**Return**
None

**Scriptable**
Yes

### RemoveExcludedTag

Drops an excluded tag from this component's activation filtering criteria. The trigger is reevaluated as a result, and any entities inside that no longer meet the tag criteria are ejected.

**Parameters**
const `Tag&` **excludedTag** – *Tag to be removed*

**Return**
None

**Scriptable**
Yes

### EBus Notification Bus Interface

The request functions below pair with the EBus interface so your game's other components can communicate.

For more on working with the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

The **Trigger** component pushes notifications to:
+ Entities listening on the TriggerAreaNotificationBus for the entity carrying the trigger.
+ Entities listening on the TriggerAreaEntityNotificationBus for the entity moving into or out of the trigger.


Prerequisites: [owning section or bus context](component-properties.md).
