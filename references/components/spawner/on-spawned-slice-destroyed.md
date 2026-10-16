# Spawner: OnSpawnedSliceDestroyed

<a id="source-onspawnedslicedestroyed"></a>

Reports when a spawned slice is destroyed. That occurs once all entities from a spawn are gone, or when the slice fails to spawn.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`

**Return**
None

**Scriptable**
Yes


Prerequisites: [owning section or bus context](component-properties.md).
