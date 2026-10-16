# Lightning: SetRelativeToPlayer, GetRelativeToPlayer, SetLightningParticleEntity, GetLightningParticleEntity, SetLightEntity, GetLightEntity

<a id="source-setrelativetoplayer"></a> <a id="source-getrelativetoplayer"></a> <a id="source-setlightningparticleentity"></a> <a id="source-getlightningparticleentity"></a> <a id="source-setlightentity"></a> <a id="source-getlightentity"></a>

Sets whether the lightning effect's starting point is positioned relative to the player camera.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### GetRelativeToPlayer

Yields `true` when the lightning effect's start is positioned relative to the player camera.

**Parameters**
Type: Boolean

**Return**
None

**Scriptable**
Yes

### SetLightningParticleEntity

Assigns the entity holding the **[Particle](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-particle.md)** component that serves as the lightning particle.

That entity gets destroyed once the effect ends.

**Parameters**
Type: `AZ::EntityId`

**Return**
None

**Scriptable**
Yes

### GetLightningParticleEntity

Yields the entity holding the **[Particle](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-particle.md)** component.

**Parameters**
None

**Return**
Type: `AZ::EntityId`

**Scriptable**
Yes

### SetLightEntity

Assigns the entity holding the **Light** component used for the lightning effects.

That entity gets destroyed once the effect ends.

**Parameters**
Type: `AZ::EntityId`

**Return**
None

**Scriptable**
Yes

### GetLightEntity

Yields the entity holding the **Light** component.

**Parameters**
None

**Return**
Type: `AZ::EntityId`

**Scriptable**
Yes


Prerequisites: [owning Lightning context](component-properties.md).
