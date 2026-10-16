# UiParticleEmitterBus

<a id="source-setparticleinitialvelocity"></a> <a id="source-getparticleinitialvelocityvariation"></a> <a id="source-setparticleinitialvelocityvariation"></a> <a id="source-getparticlespeed"></a> <a id="source-setparticlespeed"></a> <a id="source-getparticlespeedvariation"></a> <a id="source-setparticlespeedvariation"></a> <a id="source-getparticleacceleration"></a>

Assigns the starting velocity of emitted particles. This applies only when the emitter is not controlling the emit direction.

**Syntax**

```
void SetParticleInitialVelocity(AZ::Vector2 particleInitialVelocity)
```

### GetParticleInitialVelocityVariation

Gives back the spread in the starting velocity of particles. This applies only when the emitter is not controlling the emit direction.

**Syntax**

```
AZ::Vector2 GetParticleInitialVelocityVariation() 
```

### SetParticleInitialVelocityVariation

Assigns the spread in the starting velocity of particles. This applies only when the emitter is not controlling the emit direction.

**Syntax**

```
void SetParticleInitialVelocityVariation(AZ::Vector2 initialVelocityVariation)
```

### GetParticleSpeed

Gives back the starting particle speed. This applies only when the emitter is not controlling the emit direction.

**Syntax**

```
float GetParticleSpeed()
```

### SetParticleSpeed

Assigns the starting particle speed. This applies only when the emitter is not controlling the emit direction.

**Syntax**

```
void SetParticleSpeed(float particleSpeed)
```

### GetParticleSpeedVariation

Gives back the spread in starting particle speed. This applies only when the emitter is not controlling the emit direction.

**Syntax**

```
float GetParticleSpeedVariation()
```

### SetParticleSpeedVariation

Assigns the spread in starting particle speed. This applies only when the emitter is not controlling the emit direction.

**Syntax**

```
void SetParticleSpeedVariation(float particleSpeedVariation)
```

### GetParticleAcceleration

Gives back the acceleration of emitted particles.

**Syntax**

```
AZ::Vector2 GetParticleAcceleration()
```


Prerequisites: [owning UiParticleEmitterBus context](get-is-emitting.md).
