# Spawner: OnSpawned, OnSpawnBegin, OnSpawnEnd, OnEntitySpawned, OnEntitiesSpawned

<a id="source-onspawned"></a> <a id="source-onspawnbegin"></a> <a id="source-onspawnend"></a> <a id="source-onentityspawned"></a> <a id="source-onentitiesspawned"></a>

Reports that a slice has finished spawning.

**Parameters**
`spawnedEntities` – Entities the **Spawner** component spawned.
Type: Vector of entity IDs.

**Return**
None

**Scriptable**
Yes

### OnSpawnBegin

Reports that the slice is starting to spawn its entities.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`

**Return**
None

**Scriptable**
Yes

### OnSpawnEnd

Reports that the slice has finished spawning its entities.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`

**Return**
None

**Scriptable**
Yes

### OnEntitySpawned

Reports that an entity has spawned.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`
`spawnedEntity` – The entity ID.

**Return**
None

**Scriptable**
Yes

### OnEntitiesSpawned

Reports that entities have spawned from a slice and passes along a list of their entity IDs.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`
`spawnedEntities` – The IDs of the entities.
Type: A vector of entity IDs.

**Return**
None

**Scriptable**
No


Prerequisites: [owning section or bus context](component-properties.md).
