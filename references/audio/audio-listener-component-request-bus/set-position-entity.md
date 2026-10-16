# AudioListenerComponentRequestBus: Component Entity Lua Api Reference, SetPositionEntity, SetFullTransformEntity

<a id="source-component-entity-lua-api-reference-part-2"></a> <a id="source-setpositionentity"></a> <a id="source-setfulltransformentity"></a>

Names the entity whose position the audio listener follows.

**Syntax**

```
void SetPositionEntity(const AZ::EntityId entityId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| entityId | AZ::EntityId | The ID of the entity. |

### SetFullTransformEntity

Amounts to calling `SetRotationEntity` and `SetPositionEntity` on a single entity at once.

**Syntax**

```
void SetFullTransformEntity(const AZ::EntityId entityId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| entityId | AZ::EntityId | The ID of the entity. |


Prerequisites: [owning AudioListenerComponentRequestBus context](set-rotation-entity.md).
