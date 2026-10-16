# TriggerAreaEntityNotificationBus: TriggerAreaEntityNotificationBus, OnEntityEnteredTriggerArea, OnEntityExitedTriggerArea

<a id="source-triggerareaentitynotificationbus"></a> <a id="source-onentityenteredtriggerarea"></a> <a id="source-onentityexitedtriggerarea"></a>

Fires events tied to a particular trigger when that trigger area is entered or left.

### OnEntityEnteredTriggerArea

Signals that an `enteringEntityId` instance has entered the given trigger area.

**Syntax**

```
void OnEntityEnteredTriggerArea(AZ::EntityId triggerId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| triggerId | AZ::EntityId | The ID of the trigger that was entered. |

### OnEntityExitedTriggerArea

Signals that an `enteringEntityId` instance has left the given trigger area.

**Syntax**

```
void OnEntityExitedTriggerArea(AZ::EntityId triggerId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| triggerId | AZ::EntityId | The ID of the trigger that was exited. |
