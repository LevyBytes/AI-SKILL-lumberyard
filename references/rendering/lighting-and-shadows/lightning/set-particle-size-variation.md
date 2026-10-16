# Lightning: SetParticleSizeVariation, GetParticleSizeVariation, SetLightningDuration, GetLightningDuration, Request Bus Example Script

<a id="source-setparticlesizevariation"></a> <a id="source-getparticlesizevariation"></a> <a id="source-setlightningduration"></a> <a id="source-getlightningduration"></a> <a id="source-request-bus-example-script"></a>

Assigns the amount of random variation layered onto the particle's size.

The variation is a percentage of the **[Particle](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-particle.md)** component's **Global size scale** parameter. With a value of `0.2`, anywhere from –20% to 20% of the particle's global size is folded back into the size of the particles emitted.

So if the particle size is `1.0` and the variation is `0.5`, the range works out to: 1.0 +/– (1.0 * 0.5), that is, 1.0 +/– 50% of 1.0.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetParticleSizeVariation

Yields the amount of random variation applied to the particle's size.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetLightningDuration

Assigns how many seconds the lightning strike persists. The value governs how long the lightning particle effect runs. Throughout that window, the sky highlight and light may keep flashing.

**Parameters**
Type: Double

**Return**
None

**Scriptable**
Yes

### GetLightningDuration

Yields how many seconds the lightning strike persists.

**Parameters**
None

**Return**
Type: Double

**Scriptable**
Yes

### Request Bus Example Script

```
function example:OnActivate()
    LightningComponentRequestBus.Event.StartEffect(self.entityId)
end
```

Prerequisites: [owning Lightning context](component-properties.md).
