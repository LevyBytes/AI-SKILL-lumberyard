# Spawner

<a id="source-destroyallspawnedslices"></a> <a id="source-getcurrentlyspawnedslices"></a> <a id="source-hasanycurrentlyspawnedslices"></a> <a id="source-getcurrententitiesfromspawnedslice"></a> <a id="source-getallcurrentlyspawnedentities"></a> <a id="source-ebus-notification-bus-interface"></a>

Tears down every entity the **Spawner** component spawned. Slices still in the middle of spawning are canceled.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### GetCurrentlySpawnedSlices

Gives back the IDs of spawned slices not yet destroyed. A slice counts as destroyed once all of its entities are gone. Slices that have not finished spawning are included too. Only slices spawned by this **Spawner** component come back from this function.

**Parameters**
None

**Return**
Type: Vector of `SliceInstantiationTickets`.

**Scriptable**
Yes

### HasAnyCurrentlySpawnedSlices

Reports whether this **Spawner** component has spawned any slices at all, counting those not yet destroyed. A slice counts as destroyed once all of its entities are gone. Returns `true` if any slices are still mid-spawn.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### GetCurrentEntitiesFromSpawnedSlice

Gives back the IDs of the current entities from a slice that spawned. Keep in mind spawning is not instantaneous; while a slice is still spawning, no entities are returned. An entity destroyed after being spawned has its ID left out. This function can only query slices spawned by this **Spawner** component.

**Parameters**
`ticket` – The ID of the spawned slice.
Type: `SliceInstantiationTicket`

**Return**
Type: Vector of entity IDs.

**Scriptable**
Yes

### GetAllCurrentlySpawnedEntities

Gives back the IDs of every entity still in existence that this **Spawner** component spawned. Spawning is not instantaneous; while a slice is still spawning, its entities are not returned. An entity destroyed after being spawned has its ID left out.

**Parameters**
None

**Return**
Type: Vector of entity IDs.

**Scriptable**
Yes

### EBus Notification Bus Interface

The EBus notification functions below pair with the **Spawner** component so your game's other components can communicate.

For more on working with the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).


Prerequisites: [owning section or bus context](component-properties.md).
