# Component Entity Lua Api Reference (part 3)

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

**Returns:** How many states exist.

**Return Type:** `AZ::u32`

**Default Return:** `0`

### GetCurrentState

Returns the state that is currently active.

**Syntax**

```
const char* GetCurrentState()
```

**Returns:** The active state.

**Return Type:** `const char*`

**Default Return:** `nullptr`

### SimpleStateComponentNotificationBus

The events dispatched by the Simple State component travel over this EBus interface.

### OnStateChanged

Signals a transition from `oldState` across to `newState`.

**Syntax**

```
void OnStateChanged(const char* oldState, const char* newState)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| oldState | char | What the prior state was named. |
| newState | char | What the incoming state is named. |

### SpawnerComponentRequestBus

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

### SpawnerComponentNotificationBus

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

### TagComponentRequestBus

Offers services for handling entity tags.

### HasTag

Tests whether an entity carries a given tag.

**Syntax**

```
bool HasTag(const Tag&)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tag | Tag | Which tag to look for. |

**Returns:** `true` when the entity carries the given tag; otherwise `false`.

**Return Type:** `bool`

**Default Return:** `false`

### AddTag

Attaches the given tag to the entity unless it already carries it.

**Syntax**

```
void AddTag(const Tag&)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| Tag | Tag | Which tag to attach. |

### AddTags

Attaches a given set of tags to the entity when that set is not already present on it.

**Syntax**

```
void AddTags(const Tags& tags)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tags | Tags | The set of tags to attach. |

### RemoveTag

Detaches a given tag from the entity whenever that tag is present.

**Syntax**

```
void RemoveTag(const Tag&)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tag | Tag | Which tag to detach. |

### RemoveTags

Detaches the given set of tags from the entity when that set is present on it.

**Syntax**

```
void RemoveTags(const Tags& tags)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| tags | Tags | The set of tags to detach. |

### GetTags

Fetches the entity's set of tags.

**Syntax**

```
const Tags& GetTags()
```

**Returns:** The tags currently on the entity.

**Return Type:** `static Tags`

**Default Return:** `s_emptyTags`

### TagGlobalRequestBus

Offers services for looking up Tags across entities.

### RequestTaggedEntities

Looks up tagged entities. A handler answers when it holds the tag (that is, it is listening on that tag's channel). Apply `AZ::EbusAggregateResults` to capture more than just the first responder.

**Syntax**

```
const AZ::EntityId RequestTaggedEntities()
```

**Returns:** The ID of one entity that holds a tag.

**Return Type:** `const AZ::EntityId`

**Default Return:** `s_invalidEntityId`

### TagGlobalNotificationBus

Receives notifications about global Tag components.

### OnEntityTagAdded

Signals that a tag was attached to an entity. On connecting to the tag global notification bus, your `OnEntityTagAdded` handler runs once per entity that already holds a tag. From then on, you are notified each time an entity picks up or drops a tag.

**Syntax**

```
void OnEntityTagAdded(const AZ::EntityId&)
```

### OnEntityTagRemoved

Signals that a Tag was detached from an entity.

**Syntax**

```
void OnEntityTagRemoved(const AZ::EntityId&)
```

### TagComponentNotificationsBus

Sends out notifications about entity tags.

### OnTagAdded

Tells listeners that a tag was attached.

**Syntax**

```
void OnTagAdded(const Tag&)
```

### OnTagRemoved

Tells listeners that a tag was detached.

**Syntax**

```
void OnTagRemoved(const Tag&)
```

### TriggerAreaRequestsBus

Handles the requests made to the Trigger Area component through this EBus interface.

### AddRequiredTag

Appends a required tag to the current component's activation filtering criteria.

**Syntax**

```
void AddRequiredTag(const Tag& requiredTag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requiredTag | Tag | The tag being added to the activation filtering criteria. |

### RemoveRequiredTag

Strips a required tag out of the current component's activation filtering criteria.

**Syntax**

```
void RemoveRequiredTag(const Tag& requiredTag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| requiredTag | Tag | The tag being removed from the activation filtering criteria. |

### AddExcludedTag

Appends an excluded tag to the current component's activation filtering criteria.

**Syntax**

```
void AddExcludedTag(const Tag& excludedTag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| excludedTag | Tag | The excluded tag being added to the activation filtering criteria. |

### RemoveExcludedTag

Strips an excluded tag out of the current component's activation filtering criteria.

**Syntax**

```
void RemoveExcludedTag(const Tag& excludedTag)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| excludedTag | Tag | The excluded tag being removed from the activation filtering criteria. |

### TriggerAreaNotificationBus

For a given trigger area, this EBus deals with the events fired as an entity comes in or goes out.

### OnTriggerAreaEntered

Signals that an entity has come into the trigger area.

**Syntax**

```
void OnTriggerAreaEntered(AZ::EntityId enteringEntityId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| enteringEntityId | AZ::EntityId | The ID of the entity that came into the trigger area. |

### OnTriggerAreaExited

Signals that an entity has left the trigger area.

**Syntax**

```
void OnTriggerAreaExited(AZ::EntityId exitingEntityId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| exitingEntityId | AZ::EntityId | The ID of the entity that left the trigger area. |

### TriggerAreaEntityNotificationBus

Fires events tied to a particular trigger when that trigger area is entered or left.

### OnEntityEnteredTriggerArea

Signals that an `enteringEntityId` instance has entered the given trigger area.

**Syntax**

```
void OnEntityEnteredTriggerArea(AZ::EntityId triggerId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| triggerId | AZ::EntityId | The ID of the trigger that was entered. |

### OnEntityExitedTriggerArea

Signals that an `enteringEntityId` instance has left the given trigger area.

**Syntax**

```
void OnEntityExitedTriggerArea(AZ::EntityId triggerId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| triggerId | AZ::EntityId | The ID of the trigger that was exited. |

### BoxShapeComponentRequestsBus

The services that the Box Shape component supplies.

### GetBoxConfiguration

Fetches the box configuration.

**Syntax**

```
BoxShapeConfiguration GetBoxConfiguration()
```

**Return Type:** `BoxShapeConfiguration`

**Default Return:** `BoxShapeConfiguration()`

### SetBoxDimensions

Gives the Box Shape new dimensions.

**Syntax**

```
void SetBoxDimensions(AZ::Vector3 newDimensions)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| newDimensions | AZ::Vector3 | The sizes to apply along the X, Y, and Z axes. |

### CapsuleShapeComponentRequestsBus

The services that the Capsule Shape Component supplies.

### GetCapsuleConfiguration

Fetches the capsule configuration.

**Syntax**

```
CapsuleShapeConfiguration GetCapsuleConfiguration()
```

**Returns:** The capsule configuration.

**Return Type:** `CapsuleShapeConfiguration`

**Default Return:** `CapsuleShapeConfiguration`()

### SetHeight

Sets the capsule's full end-to-end height, counting the cylinder along with both caps.

**Syntax**

```
void SetHeight(float newHeight)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| newHeight | float | The capsule's new height. |

### SetRadius

Sets the capsule's radius.

**Syntax**

```
void SetRadius(float newRadius)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| newRadius | float | The capsule's new radius. |

### CylinderShapeComponentRequestsBus

The messages for the Cylinder Shape component pass through this EBus interface.

### GetCylinderConfiguration

Fetches the cylinder configuration.

**Syntax**

```
CylinderShapeConfiguration GetCylinderConfiguration()
```

**Returns:** The cylinder configuration.

**Return Type:** `CylinderShapeConfiguration`

**Default Return:** `CylinderShapeConfiguration`()

### SetHeight

Sets the cylinder's height.

**Syntax**

```
void SetHeight(float newHeight)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| newHeight | float | The cylinder's height. |

### SetRadius

Sets the cylinder's radius.

**Syntax**

```
void SetRadius(float newRadius)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| newRadius | float | The cylinder's radius. |

### ShapeComponentRequestsBus

Deals with requests for the services the Shape component supplies.

### GetShapeType

Fetches what kind of shape a component is.

**Syntax**

```
AZ::Crc32 GetShapeType()
```

**Returns:** A Crc32 value identifying the current component's shape type.

**Return Type:** `AZ::Crc32`

**Default Return:** `AZ::Crc32()`

### IsPointInside

Tests whether a given point falls inside or outside a shape.

**Syntax**

```
bool IsPointInside(const AZ::Vector3& point)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| point | AZ::Vector3 | The coordinates of the point under test. |

**Returns:** A `bool` reporting whether the point lies inside or outside.

**Return Type:** `bool`

**Default Return:** `false`

### DistanceFromPoint

Fetches how far the given point sits from the shape, at minimum.

**Syntax**

```
float DistanceFromPoint(const AZ::Vector3& point)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| point | AZ::Vector3 | The coordinates of the point whose distance is being measured. |

**Returns:** A float giving the point's distance from the shape.

**Return Type:** `float`

**Default Return:** `0.f`

### DistanceSquaredFromPoint

Fetches the smallest squared distance between the given point and the shape.

**Syntax**

```
float DistanceSquaredFromPoint(const AZ::Vector3& point)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| point | AZ::Vector3 | The coordinates of the point whose squared distance is being measured. |

**Returns:** A float holding the smallest squared distance between the given point and the shape.

**Return Type:** `float`

**Default Return:** `0.f`

### ShapeComponentNotificationsBus

Notifications emitted by the shape component.

### OnShapeChanged

Signals that the shape component was altered.
