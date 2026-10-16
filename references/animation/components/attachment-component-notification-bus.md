# AttachmentComponentNotificationBus: AttachmentComponentNotificationBus, OnAttached, OnDetached

<a id="source-attachmentcomponentnotificationbus"></a> <a id="source-onattached"></a> <a id="source-ondetached"></a>

This EBus interface handles events raised by the `AttachmentComponent`. The `AttachmentComponent` lets one entity "stick" to a chosen bone on a target entity.

### OnAttached

The entity has attached to the target.

**Syntax**

```
void OnAttached(AZ::EntityId targetId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| targetId | AZ::EntityId | The target being attached to. |

### OnDetached

The entity is detaching from the target.

**Syntax**

```
void OnDetached(AZ::EntityId targetId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| targetId | AZ::EntityId | The target being detached from. |
