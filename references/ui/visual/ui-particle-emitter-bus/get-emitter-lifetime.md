# UiParticleEmitterBus

<a id="source-getemitterlifetime"></a> <a id="source-setemitterlifetime"></a> <a id="source-getisparticlecountlimited"></a> <a id="source-setisparticlecountlimited"></a> <a id="source-getmaxparticles"></a> <a id="source-setmaxparticles"></a> <a id="source-getemittershape"></a>

Gives back the emitter's full lifetime in seconds. Once that lifetime elapses, emission stops.

**Syntax**

```
float GetEmitterLifetime()
```

### SetEmitterLifetime

Assigns the emitter's full lifetime in seconds. Once that lifetime elapses, emission stops.

**Syntax**

```
void SetEmitterLifetime(float emitterLifetime)
```

### GetIsParticleCountLimited

Gives back whether the count of active particles is capped.

**Syntax**

```
bool GetIsParticleCountLimited()
```

### SetIsParticleCountLimited

Assigns whether the count of active particles is capped.

**Syntax**

```
void SetIsParticleCountLimited(bool particleCountLimited)
```

### GetMaxParticles

Gives back the cap on how many particles can be active.

**Syntax**

```
AZ::u32 GetMaxParticles()
```

### SetMaxParticles

Assigns the cap on how many particles can be active.

**Syntax**

```
void SetMaxParticles(AZ::u32 maxParticles)
```

### GetEmitterShape

Gives back the emitter's current shape.

**Syntax**

```
eUiEmitShape GetEmitterShape()
```

These are the emitter shapes available.

```
enum eUiEmitShape
    {
        eUiEmitShape_Point,
        eUiEmitShape_Circle,
        eUiEmitShape_Quad
    };
```


Prerequisites: [owning UiParticleEmitterBus context](get-is-emitting.md).
