# Transform: GetLocalTranslation, MoveEntity, SetWorldX, SetWorldY, SetWorldZ, GetWorldX, GetWorldY

<a id="source-getlocaltranslation"></a> <a id="source-moveentity"></a> <a id="source-setworldx"></a> <a id="source-setworldy"></a> <a id="source-setworldz"></a> <a id="source-getworldx"></a> <a id="source-getworldy"></a>

Fetches the entity's translation in local space, taken relative to its parent entity.

**Parameters**
None

**Return**
Entity's local space, in x, y, and z coordinates.
Type: Vector3

### MoveEntity

Shifts the entity through world space.

**Parameters**
Offset in world space, in x, y, and z coordinates.
Type: Vector3

**Return**
None

### SetWorldX

Sets the entity's x-axis translation coordinate in world space.

**Parameters**
X-axis coordinate in world space.
Type: Float

**Return**
None

### SetWorldY

Sets the entity's y-axis translation coordinate in world space.

**Parameters**
Y-axis coordinate in world space.
Type: Float

**Return**
None

### SetWorldZ

Sets the entity's z-axis translation coordinate in world space.

**Parameters**
Z-axis coordinate in world space.
Type: Float

**Return**
None

### GetWorldX

Fetches the entity's x-axis translation coordinate in world space.

**Parameters**
None

**Return**
X-axis coordinate in world space.
Type: Float

### GetWorldY

Fetches the entity's y-axis translation coordinate in world space.

**Parameters**
None

**Return**
Y-axis coordinate in world space.
Type: Float


Prerequisites: [owning Transform context](component-properties.md).
