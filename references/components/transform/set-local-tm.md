# Transform: SetLocalTM, GetWorldTM, SetWorldTM, GetLocalAndWorld, SetWorldTranslation, SetLocalTranslation, GetWorldTranslation

<a id="source-setlocaltm"></a> <a id="source-getworldtm"></a> <a id="source-setworldtm"></a> <a id="source-getlocalandworld"></a> <a id="source-setworldtranslation"></a> <a id="source-setlocaltranslation"></a> <a id="source-getworldtranslation"></a>

Sets the entity's local transform, taken relative to its parent entity, and alerts every listener.

**Parameters**
Entity's local transform.

**Return**
None

### GetWorldTM

Hands back the entity's world transform, the parent entity's transform included.

**Parameters**
None

**Return**
Entity's world transform.

### SetWorldTM

Sets the world transform and alerts every listener.

**Parameters**
Entity's world transform.

**Return**
None

### GetLocalAndWorld

Pulls back both the entity's local and world transforms.

**Parameters**
Transform [out] – Local transform, relative to parent entity.
Transform [out] – World transform.

**Return**
None

### SetWorldTranslation

Sets the entity's translation in world space.

**Parameters**
New world space location, in x, y, and z coordinates.
Type: Vector3

**Return**
None

### SetLocalTranslation

Sets the entity's translation in local space, taken relative to its parent entity.

**Parameters**
New local space location, in x, y, and z coordinates.
Type: Vector3

**Return**
None

### GetWorldTranslation

Fetches the entity's translation in world space.

**Parameters**
None

**Return**
Entity's world space, in x, y, and z coordinates.
Type: Vector3


Prerequisites: [owning Transform context](component-properties.md).
