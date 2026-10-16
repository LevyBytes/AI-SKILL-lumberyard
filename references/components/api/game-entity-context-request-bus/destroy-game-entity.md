# GameEntityContextRequestBus: GameEntityContextRequestBus, DestroyGameEntity, DestroyGameEntityAndDescendants, ActivateGameEntity, DeactivateGameEntity

<a id="source-gameentitycontextrequestbus"></a> <a id="source-destroygameentity"></a> <a id="source-destroygameentityanddescendants"></a> <a id="source-activategameentity"></a> <a id="source-deactivategameentity"></a>

This EBus interface issues requests to the game entity context component.

### DestroyGameEntity

Removes an entity. It is deactivated at once and removed on the following tick.

**Syntax**

```
void DestroyGameEntity(const AZ::EntityId& id)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| id | AZ::EntityId | The ID of the entity to remove. |

### DestroyGameEntityAndDescendants

Removes an entity together with all of its descendants; the entity and its descendants deactivate at once and are removed on the following tick.

**Syntax**

```
void DestroyGameEntityAndDescendants(AZ::EntityId& id)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| id | AZ::EntityId | The ID of the entity to remove. Its descendants are removed as well. |

### ActivateGameEntity

Activates the entity identified by the given ID.

**Syntax**

```
void ActivateGameEntity(AZ::EntityId& id)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| id | AZ::EntityId | The ID of the entity to activate. |

### DeactivateGameEntity

Deactivates the entity identified by the given ID.

**Syntax**

```
void DeactivateGameEntity(AZ::EntityId& id)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| id | AZ::EntityId | The ID of the entity to deactivate. |
