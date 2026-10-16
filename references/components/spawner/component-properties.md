# Spawner: Spawner, Spawner Component Properties, EBus Request Bus Interface, Spawn, SpawnRelative

<a id="source-spawner"></a> <a id="source-spawner-1"></a> <a id="source-spawner-component-properties"></a> <a id="source-ebus-request-bus-interface"></a> <a id="source-spawn"></a> <a id="source-spawnrelative"></a>

Reach for the **Spawner** component when you want to spawn a design-time or runtime dynamic slice (`*.dynamicslice`) at an entity's location, optionally with an offset.

**Contents**
+ [Spawner Component Properties](component-properties.md)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spawner.md#component-spawner-spawnercomponentrequestbus)
  + [Spawn](component-properties.md#source-spawn)
  + [SpawnRelative](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spawner.md#spawner-ebus-spawn-relative)
  + [SpawnAbsolute](spawn-absolute.md)
  + [SpawnSlice](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spawner.md#spawner-ebus-spawn-slice)
  + [SpawnSliceRelative](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spawner.md#spawner-ebus-spawn-slice-relative)
  + [SpawnSliceAbsolute](spawn-absolute.md)
  + [DestroySpawnedSlice](spawn-absolute.md)
  + [DestroyAllSpawnedSlices](destroy-all-spawned-slices.md)
  + [GetCurrentlySpawnedSlices](destroy-all-spawned-slices.md)
  + [HasAnyCurrentlySpawnedSlices](destroy-all-spawned-slices.md)
  + [GetCurrentEntitiesFromSpawnedSlice](destroy-all-spawned-slices.md)
  + [GetAllCurrentlySpawnedEntities](destroy-all-spawned-slices.md)
+ [EBus Notification Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spawner.md#component-spawner-notification-bus)
  + [OnSpawned](on-spawned.md)
  + [OnSpawnBegin](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spawner.md#spawner-ebus-on-spawn-begin)
  + [OnSpawnEnd](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spawner.md#spawner-ebus-on-spawn-end)
  + [OnEntitySpawned](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spawner.md#spawner-ebus-on-entity-spawned)
  + [OnEntitiesSpawned](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spawner.md#spawner-ebus-on-entities-spawned)
  + [OnSpawnedSliceDestroyed](on-spawned-slice-destroyed.md)

### Spawner Component Properties

These are the properties of the **Spawner** component:

**Dynamic slice**
Which slice to spawn.

**Spawn on activate**
When selected, the component spawns its chosen slice the moment it activates.
Default value: `False`

**Destroy on deactivate**
When selected, the component tears down any slices it spawned the moment it deactivates.
Default value: `False`

### EBus Request Bus Interface

The request functions below pair with the **Spawner** component's EBus interface so your game's other components can communicate.

For more on working with the Event Bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

The ID of a spawning slice is a `SliceInstantiationTicket`. With that ID, the **Spawner** component lets you act on the entities that originated from the spawned slice. As one example, calling the [DestroySpawnedSlice](spawn-absolute.md) function tears down every entity belonging to that spawned slice.

### Spawn

Spawns the chosen slice at the location of the entity.

**Parameters**
None

**Return**
The ID of the spawning slice.
Type: `SliceInstantiationTicket`

**Scriptable**
Yes

### SpawnRelative

Spawns the chosen slice at the entity's location, shifted by the given relative `offset`.

**Parameters**
`offset` – The coordinates to offset the slice when it spawns.
Type: Transform

**Return**
The ID of the spawning slice.
Type: `SliceInstantiationTicket`

**Scriptable**
Yes
