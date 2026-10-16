# UiParticleEmitterBus

<a id="source-getparticleinitialdirectiontype"></a> <a id="source-setparticleinitialdirectiontype"></a> <a id="source-getemitangle"></a> <a id="source-setemitangle"></a> <a id="source-getemitanglevariation"></a> <a id="source-setemitanglevariation"></a> <a id="source-getisparticlelifetimeinfinte"></a>

Gives back the method used to compute the starting direction of emitted particles.

**Syntax**

```
eUiParticleInitialDirectionType GetParticleInitialDirectionType()
```

These are the available choices.

```
enum eUiParticleInitialDirectionType
    {
        eUiParticleInitialDirectionType_RelativeToEmitAngle,
        eUiParticleInitialDirectionType_RelativeToEmitterCenter
    };
```

### SetParticleInitialDirectionType

Assigns the method used to compute the starting direction of emitted particles.

**Syntax**

```
void SetVariable(eUiEmitShape emitShape)
```

For the direction types available, refer to `GetParticleInitialDirectionType`.

### GetEmitAngle

Gives back, in degrees clockwise from straight up, the angle particles emit along.

**Syntax**

```
float GetEmitAngle()
```

### SetEmitAngle

Assigns, in degrees clockwise from straight up, the angle particles emit along.

**Syntax**

```
void SetEmitAngle(float emitAngle)
```

### GetEmitAngleVariation

Gives back, in degrees, how much the emit angle varies. A variation of 10, for instance, allows plus or minus 10 degrees on either side of the current emit angle.

**Syntax**

```
float GetEmitAngleVariation()
```

### SetEmitAngleVariation

Assigns, in degrees, how much the emit angle varies. A variation of 10, for instance, allows plus or minus 10 degrees on either side of the current emit angle.

**Syntax**

```
void SetEmitAngleVariation(float emitAngleVariation) 
```

### GetIsParticleLifetimeInfinte

Gives back whether emitted particles last indefinitely.

**Syntax**

```
bool GetIsParticleLifetimeInfinite()
```


Prerequisites: [owning UiParticleEmitterBus context](get-is-emitting.md).
