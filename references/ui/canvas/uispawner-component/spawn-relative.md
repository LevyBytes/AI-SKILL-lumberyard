# UISpawner Component: SpawnRelative, SpawnViewport, SpawnSlice, SpawnSliceRelative, SpawnSliceViewport, EBus Notification Bus Interface, OnSpawnBegin

<a id="source-spawnrelative"></a> <a id="source-spawnviewport"></a> <a id="source-spawnslice"></a> <a id="source-spawnslicerelative"></a> <a id="source-spawnsliceviewport"></a> <a id="source-ebus-notification-bus-interface"></a> <a id="source-onspawnbegin"></a>

Spawns the UI slice named on the component at the entity's position, shifted by the given relative offset.

**Parameters**
`Relative` – The offset position from the entity with the spawner component.

**Return**
The slice instantiation ticket for this spawn.

**Scriptable**
Yes

### SpawnViewport

Spawns the slice named on the component at the supplied viewport position.

**Parameters**
`Pos` – The viewport position at which to spawn the slice.

**Return**
The slice instantiation ticket for this spawn.

**Scriptable**
Yes

### SpawnSlice

Spawns the supplied slice at the entity's position.

**Parameters**
`slice` – Specifies the slice asset to be spawned.

**Return**
The slice instantiation ticket for this spawn.

**Scriptable**
No

### SpawnSliceRelative

Spawns the supplied slice at the entity's position, shifted by the relative offset.

**Parameters**
`slice` – Specifies the slice asset to be spawned.
`relative` – The offset position from the entity with the spawner component.

**Return**
The slice instantiation ticket for this spawn.

**Scriptable**
No

### SpawnSliceViewport

Spawns the supplied slice at the supplied viewport position.

**Parameters**
`slice` – Specifies the slice asset to be spawned.
`pos` – The viewport position at which to spawn the slice.

**Return**
The slice instantiation ticket for this spawn.

**Scriptable**
Yes

### EBus Notification Bus Interface

The notification functions below, used through the UiSpawnerNotificationBus EBus interface, let this component talk to the rest of your game's components.

For more on the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

### OnSpawnBegin

Signals that the slice has spawned though its entities aren't active yet. The [OnEntitySpawned](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ui-editor-components-spawner.md#ui-editor-components-spawner-notification-bus-onentityspawned) events are about to fire.

**Parameters**
`ticket` – The slice instantiation ticket that is returned by the spawn function. These can be compared in order to know which spawn request it relates to.

**Scriptable**
Yes


Prerequisites: [owning section or bus context](example-uispawner-component.md).
