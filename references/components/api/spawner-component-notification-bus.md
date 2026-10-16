# SpawnerComponentNotificationBus: SpawnerComponentNotificationBus, OnSpawnBegin, OnSpawnEnd, OnEntitySpawned

<a id="source-spawnercomponentnotificationbus"></a> <a id="source-onspawnbegin"></a> <a id="source-onspawnend"></a> <a id="source-onentityspawned"></a>

The events dispatched by the `SpawnerComponent.` travel over this EBus interface.

### OnSpawnBegin

Signals that a slice has spawned while its entities are still inactive. The `OnEntitySpawned` events are about to follow.

**Syntax**

```
void OnSpawnBegin(const AzFramework::SliceInstantiationTicket& ticket)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| ticket | AzFramework::SliceInstantiationTicket | The slice instantiation ticket. |

### OnSpawnEnd

Signals that the spawn has finished. Every `OnEntitySpawned` event has now been sent.

**Syntax**

```
void OnSpawnEnd(const AzFramework::SliceInstantiationTicket& ticket)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| ticket | AzFramework::SliceInstantiationTicket | The slice instantiation ticket. |

### OnEntitySpawned

Signals that an entity has spawned. One such call fires per entity spawned within a slice.

**Syntax**

```
void OnEntitySpawned(const AzFramework::SliceInstantiationTicket& ticket, const AZ::EntityId& spawnedEntities)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| ticket | AzFramework::SliceInstantiationTicket | The slice instantiation ticket. |
| spawnedEntities | AZ::EntityId | The spawned entity's ID. |
