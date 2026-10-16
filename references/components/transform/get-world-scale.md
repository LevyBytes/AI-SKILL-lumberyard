# Transform: GetWorldScale, GetParentId, SetParent, SetParentRelative, GetChildren, GetAllDescendants, GetEntityAndAllDescendants, IsStaticTransform

<a id="source-getworldscale"></a> <a id="source-getparentid"></a> <a id="source-setparent"></a> <a id="source-setparentrelative"></a> <a id="source-getchildren"></a> <a id="source-getalldescendants"></a> <a id="source-getentityandalldescendants"></a> <a id="source-isstatictransform"></a>

Fetches the scale value along each axis in world space. Be aware that when the transform is rotated and inherits a parent transform scale, it becomes skewed, so the world scale this function returns is not reliable.

**Parameters**
None

**Return**
Scale values for each axis in world space.
Type: Vector3

### GetParentId

Hands back the ID of the parent entity. When the entity has no parent, the returned entity ID is invalid.

**Parameters**
None

**Return**
EntityID of the parent
Type: Int

### SetParent

Assigns the entity's parent entity and alerts every listener. The entity's local transform is relocated into the parent entity's space so its world transform is kept intact.

**Parameters**
EntityId – Parent entity ID
Type: Int

**Return**
None

### SetParentRelative

Assigns the entity's parent entity, shifts the transform relative to that parent, and alerts every listener. This one treats the world transform as a local transform and shifts it relative to the parent entity.

**Parameters**
EntityId – Parent entity ID
Type: Int

**Return**
None

### GetChildren

Hands back the entity IDs of this entity's immediate children.

**Parameters**
None

**Return**
Vector of EntityIds

### GetAllDescendants

Hands back the entity IDs of every descendant of the entity — its children, their children, and onward. The IDs come back in breadth-first order.

**Parameters**
None

**Return**
Vector of EntityIds

### GetEntityAndAllDescendants

Hands back the entity ID of the entity together with all of its descendants — its children, their children, and onward. The IDs come back in breadth-first order, with this entity's own ID leading the list.

**Parameters**
None

**Return**
Vector of EntityIds

### IsStaticTransform

Reports whether the transform is static. A static transform stays put and ignores any request to move it.

**Parameters**
None

**Return**
Boolean


Prerequisites: [owning Transform context](component-properties.md).
