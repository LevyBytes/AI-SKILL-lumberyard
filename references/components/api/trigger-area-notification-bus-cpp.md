# TriggerAreaNotificationBus: TriggerAreaNotificationBus, OnTriggerAreaEntered, OnTriggerAreaExited

<a id="source-triggerareanotificationbus"></a> <a id="source-ontriggerareaentered"></a> <a id="source-ontriggerareaexited"></a>

For a given trigger area, this EBus deals with the events fired as an entity comes in or goes out.

### OnTriggerAreaEntered

Signals that an entity has come into the trigger area.

**Syntax**

```
void OnTriggerAreaEntered(AZ::EntityId enteringEntityId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| enteringEntityId | AZ::EntityId | The ID of the entity that came into the trigger area. |

### OnTriggerAreaExited

Signals that an entity has left the trigger area.

**Syntax**

```
void OnTriggerAreaExited(AZ::EntityId exitingEntityId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| exitingEntityId | AZ::EntityId | The ID of the entity that left the trigger area. |
