# UiParticleEmitterBus

<a id="source-getparticleemitrate"></a> <a id="source-setparticleemitrate"></a> <a id="source-getisemitonactivate"></a> <a id="source-setisemitonactivate"></a> <a id="source-getishitparticlecountonactivate"></a> <a id="source-setishitparticlecountonactivate"></a> <a id="source-getisemitterlifetimeinfinite"></a> <a id="source-setisemitterlifetimeinfinite"></a>

Gives back the emitter's current emit rate, expressed in particles per second.

**Syntax**

```
float GetParticleEmitRate()
```

### SetParticleEmitRate

Assigns the emitter's current emit rate, expressed in particles per second.

**Syntax**

```
void SetParticleEmitRate(float particleEmitRate) 
```

### GetIsEmitOnActivate

Gives back whether the emitter begins emitting the moment the component activates.

**Syntax**

```
bool GetIsEmitOnActivate()
```

### SetIsEmitOnActivate

Assigns whether the emitter begins emitting the moment the component activates.

**Syntax**

```
void SetIsEmitOnActivate(bool emitOnActivate)
```

### GetIsHitParticleCountOnActivate

Gives back whether the average particle count is emitted and processed as the emitter starts emitting.

**Syntax**

```
bool GetIsHitParticleCountOnActivate()
```

### SetIsHitParticleCountOnActivate

Assigns whether the average particle count is emitted and processed as the emitter starts emitting.

**Syntax**

```
void SetIsHitParticleCountOnActivate(bool hitParticleCountOnActivate)
```

### GetIsEmitterLifetimeInfinite

Gives back whether the emitter's lifetime runs without limit.

**Syntax**

```
bool GetIsEmitterLifetimeInfinite()
```

### SetIsEmitterLifetimeInfinite

Assigns whether the emitter's lifetime runs without limit.

**Syntax**

```
void SetIsEmitterLifetimeInfinite(bool emitterLifetimeInfinite)
```


Prerequisites: [owning UiParticleEmitterBus context](get-is-emitting.md).
