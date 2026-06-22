# Uiparticleemittercomponent (part 1)

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

### UIParticleEmitterComponent

Manages the emission of two-dimensional particles. Its source code lives at `\dev\Gems\LyShine\Code\Source\UiParticleEmitterComponent.*`.

### UiParticleEmitterBus

Handles message servicing for the `UiParticleEmitterComponent`.

### GetIsEmitting

Gives back whether the emitter is presently emitting.

**Syntax**

```
bool GetIsEmittingColor()
```

### SetIsEmitting

Assigns whether the emitter is presently emitting.

**Syntax**

```
void SetIsEmitting(bool isEmitting)
```

### GetIsRandomSeedFixed

Gives back whether a fixed random seed drives the emitter.

**Syntax**

```
bool GetIsRandomSeedFixed()
```

### SetIsRandomSeedFixed

Assigns whether a fixed random seed drives the emitter.

**Syntax**

```
void SetRandomSeed(bool randomSeedFixed)
```

### GetRandomSeed

Gives back the random seed in use.

**Syntax**

```
int GetRandomSeed()
```

### SetRandomSeed

Assigns the random seed the emitter uses.

**Syntax**

```
void SetRandomSeed(int randomSeed)
```

### GetIsParticlePositionRelativeToEmitter

Gives back whether emitted particles travel relative to the emitter.

**Syntax**

```
bool GetIsParticlePositionRelativeToEmitter()
```

### SetIsParticlePositionRelativeToEmitter

Assigns whether emitted particles travel relative to the emitter.

**Syntax**

```
void SetIsParticlePositionRelativeToEmitter(bool relativeToEmitter)
```

### GetParticleEmitRate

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

### GetEmitterLifetime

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

### SetEmitterShape

Assigns the emitter's current shape.

**Syntax**

```
void SetVariable(eUiEmitShape emitShape)
```

For the emitter shapes available, refer to `GetEmitterShape`.

### GetIsEmitOnEdge

Gives back whether particles spawn along the edge of the chosen shape.

**Syntax**

```
bool GetIsEmitOnEdge()
```

### SetIsEmitOnEdge

Assigns whether particles spawn along the edge of the chosen shape.

**Syntax**

```
void SetIsEmitOnEdge(bool emitOnEdge)
```

### GetInsideEmitDistance

Gives back how far inside the emitter shape's edge particles spawn.

**Syntax**

```
float GetInsideEmitDistance()
```

### SetInsideEmitDistance

Assigns how far inside the emitter shape's edge particles spawn.

**Syntax**

```
void SetInsideEmitDistance(float insideEmitDistance)
```

### GetOutsideEmitDistance

Gives back how far outside the emitter shape's edge particles spawn.

**Syntax**

```
float GetOutsideEmitDistance()
```

### SetOutsideEmitDistance

Assigns how far outside the emitter shape's edge particles spawn.

**Syntax**

```
void SetOutsideEmitDistance(float outsideEmitDistance)
```

### GetParticleInitialDirectionType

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

### SetIsParticleLifetimeInfinite

Assigns whether emitted particles last indefinitely.

**Syntax**

```
void SetIsParticleLifetimeInfinite(bool infiniteLifetime)
```

### GetParticleLifetime

Gives back, in seconds, how long emitted particles last.

**Syntax**

```
float GetParticleLifetime()
```

### SetParticleLifetime

Assigns, in seconds, the starting lifetime of emitted particles.

**Syntax**

```
void SetParticleLifetime(float lifetime)
```

### GetParticleLifetimeVariation

Gives back how much the lifetime of emitted particles varies. A variation of 5 seconds, for instance, spans 5 seconds on either side of the chosen starting lifetime.

**Syntax**

```
float GetParticleLifetimeVariation()
```

### SetParticleLifetimeVariation

Assigns how much the lifetime of emitted particles varies. A variation of 5 seconds, for instance, spans 5 seconds on either side of the chosen starting lifetime.

**Syntax**

```
void SetPartcleLifetimeVariation(float lifetimeVariation)
```

### GetSpritePathname

Gives back where the image for the emitted particles is sourced from.

**Syntax**

```
AZStd::string GetSpritePathname()
```

### SetSpritePathname

Assigns where the image for the emitted particles is sourced from.

**Syntax**

```
void SetSpritePathname(AZStd::string spritePath)
```

### GetIsSpriteSheetAnimated

Gives back whether each particle's sprite sheet cell index advances over time.
