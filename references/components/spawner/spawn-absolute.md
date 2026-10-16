# Spawner: SpawnAbsolute, SpawnSlice, SpawnSliceRelative, SpawnSliceAbsolute, DestroySpawnedSlice

<a id="source-spawnabsolute"></a> <a id="source-spawnslice"></a> <a id="source-spawnslicerelative"></a> <a id="source-spawnsliceabsolute"></a> <a id="source-destroyspawnedslice"></a>

Spawns the supplied `slice` at the world transform you specify.

**Parameters**
`world` – The world coordinates.
Type: Transform

**Return**
The ID of the spawning slice.
Type: `SliceInstantiationTicket`

**Scriptable**
Yes

### SpawnSlice

Spawns the chosen `slice` at the location of the entity.

**Parameters**
`slice` – The dynamic slice asset.

**Return**
The ID of the spawning slice.
Type: `SliceInstantiationTicket`

**Scriptable**
No

### SpawnSliceRelative

Spawns the chosen `slice` at the entity's location, shifted by the given relative `offset`.

**Parameters**
`slice` – The dynamic slice asset.
`offset` – The coordinates to offset the slice when it spawns.
Type: Transform

**Return**
The ID of the spawning slice.
Type: `SliceInstantiationTicket`

**Scriptable**
No

### SpawnSliceAbsolute

Spawns the chosen `slice` at the world transform you specify.

**Parameters**
`slice` – The dynamic slice asset.
`world` – The world coordinates.
Type: Transform

**Return**
The ID of the spawning slice.
Type: `SliceInstantiationTicket`

**Scriptable**
No

### DestroySpawnedSlice

Tears down every entity from the slice that spawned. Should the slice still be spawning, it is canceled. A **Spawner** component can only tear down slices that it spawned itself.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`

**Return**
None

**Scriptable**
Yes


Prerequisites: [owning section or bus context](component-properties.md).
