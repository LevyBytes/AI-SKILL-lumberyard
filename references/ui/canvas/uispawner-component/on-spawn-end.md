# UISpawner Component: OnSpawnEnd, OnEntitySpawned, OnEntitiesSpawned, OnTopLevelEntitiesSpawned, OnSpawnFailed

<a id="source-onspawnend"></a> <a id="source-onentityspawned"></a> <a id="source-onentitiesspawned"></a> <a id="source-ontoplevelentitiesspawned"></a> <a id="source-onspawnfailed"></a>

Signals that a slice finished spawning. It fires a single time per spawn request, after every [OnEntitySpawned](on-spawn-end.md#source-onentityspawned) event has fired.

**Parameters**
`ticket` – The slice instantiation ticket that is returned by the spawn function. These can be compared in order to know which spawn request it relates to.

**Scriptable**
Yes

### OnEntitySpawned

Signals that an entity was made during a spawn. It fires once for each entity produced while a slice spawns.

**Parameters**
`ticket` – The slice instantiation ticket that is returned by the spawn function. These can be compared in order to know which spawn request it relates to.
`spawnedEntity` – Specifies the ID of the spawned entity.

**Scriptable**
Yes

### OnEntitiesSpawned

Hands back the full set of entities made during a spawn. It fires just once per spawn request—after the [OnEntitySpawned](on-spawn-end.md#source-onentityspawned) calls and before the [OnSpawnEnd](on-spawn-end.md#source-onspawnend) call.

**Parameters**
`ticket` – The slice instantiation ticket that is returned by the spawn function. These can be compared in order to know which spawn request it relates to.
`spawnedEntities` – Specifies the IDs of the spawned entities.

**Scriptable**
Yes

### OnTopLevelEntitiesSpawned

Hands back the full set of top-level entities made during a spawn. It fires just once per spawn request—after the [OnEntitySpawned](on-spawn-end.md#source-onentityspawned) calls and before the [OnSpawnEnd](on-spawn-end.md#source-onspawnend) call.

A top-level entity is one with no parent inside the slice. Usually each slice has a single top-level entity.

**Parameters**
`ticket` – The slice instantiation ticket returned by the spawn function. These can be compared in order to know which spawn request it relates to.
`spawnedEntities` – Specifies the IDs of the spawned top-level entities.

**Scriptable**
Yes

### OnSpawnFailed

Signals that a spawn request did not succeed.

**Parameters**
`ticket` – The slice instantiation ticket that is returned by the spawn function. These can be compared in order to know which spawn request it relates to.

**Scriptable**
Yes


Prerequisites: [owning section or bus context](example-uispawner-component.md).
