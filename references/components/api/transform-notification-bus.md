# TransformNotificationBus: TransformNotificationBus, OnTransformChanged, OnParentChanged

<a id="source-transformnotificationbus"></a> <a id="source-ontransformchanged"></a> <a id="source-onparentchanged"></a>

This EBus listens for changes to a transform.

### OnTransformChanged

Signals that the entity's local transform has changed. Any update to the local transform necessarily means the world transform changes too.

**Syntax**

```
void OnTransformChanged(const Transform& local, const Transform& world)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| local | Transform | The entity's local transform. |
| world | Transform | The world transform. |

### OnParentChanged

Signals that an entity's parent has changed. If either the prior or the new parent is invalid, that invalid `EntityId` equals `InvalidEntityId`.

**Syntax**

```
void OnParentChanged(EntityId oldParent, EntityId newParent)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| oldParent | EntityId | The entity ID belonging to the prior parent. |
| newParent | EntityId | The entity ID belonging to the new parent. |
