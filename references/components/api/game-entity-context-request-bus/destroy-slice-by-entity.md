# GameEntityContextRequestBus: DestroySliceByEntity

<a id="source-destroyslicebyentity"></a>

Removes the slice instance holding the entity with the given ID.

**Syntax**

```
bool DestroySliceByEntity(AZ::EntityId& id)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| id | AZ::EntityId |  |

**Returns**: `true` when the slice instance was removed successfully.

**Return Type:** `bool`

**Default Return:** `false`


Prerequisites: [owning GameEntityContextRequestBus context](destroy-game-entity.md).
