# SpawnerComponentRequestBus: SpawnerComponentRequestBus, Spawn, SpawnRelative, SpawnAbsolute

<a id="source-spawnercomponentrequestbus"></a> <a id="source-spawn"></a> <a id="source-spawnrelative"></a> <a id="source-spawnabsolute"></a>

The messages handled by the `SpawnerComponent` are routed through this EBus interface.

### Spawn

Instantiates the chosen slice where the entity sits.

**Syntax**

```
AzFramework::SliceInstantiationTicket Spawn()
```

**Returns:** A ticket for the slice instantiation.

**Return Type:** `AzFramework::SliceInstantiationTicket`

**Default Return:** `AzFramework::SliceInstantiationTicket`()

### SpawnRelative

Instantiates the chosen slice at the entity's position, shifted by the given relative offset.

**Syntax**

```
AzFramework::SliceInstantiationTicket SpawnRelative(const AZ::Transform& relative)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| relative | AZ::Transform | Offset measured relative to where the entity is. |

**Returns:** A ticket for the slice instantiation.

**Return Type:** `AzFramework::SliceInstantiationTicket`

**Default Return:** `AzFramework::SliceInstantiationTicket`()

### SpawnAbsolute

Instantiates the chosen slice at the world transform you provide.

**Syntax**

```
AzFramework::SliceInstantiationTicket SpawnAbsolute(const AZ::Transform& world)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| world | const AZ::Transform& | The world transform where the chosen slice is to be instantiated. |

**Returns:** A ticket for the slice instantiation.

**Return Type:** `AzFramework::SliceInstantiationTicket`

**Default Return:** `AzFramework::SliceInstantiationTicket`()
