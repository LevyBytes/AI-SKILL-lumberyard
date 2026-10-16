# UiParticleEmitterBus

<a id="source-setparticleacceleration"></a> <a id="source-getisparticlerotationfromvelocity"></a> <a id="source-setisparticlerotationfromvelocity"></a> <a id="source-getisparticleinitialrotationfrominitialvelocity"></a> <a id="source-setisparticleinitialrotationfrominitialvelocity"></a> <a id="source-getparticleinitialrotation"></a> <a id="source-setparticleinitialrotation"></a> <a id="source-getparticleinitialrotationvariation"></a>

Assigns the acceleration of emitted particles.

**Syntax**

```
void SetParticleAcceleration(AZ::Vector2 particleAcceleration)
```

### GetIsParticleRotationFromVelocity

Gives back whether a particle is oriented with its top facing the current velocity vector.

**Syntax**

```
bool GetIsParticleRotationFromVelocity()
```

### SetIsParticleRotationFromVelocity

Assigns whether a particle is oriented with its top facing the current velocity vector.

**Syntax**

```
void SetIsParticleRotationFromVelocity(bool rotationFromVelocity)
```

### GetIsParticleInitialRotationFromInitialVelocity

Gives back whether a particle starts oriented with its top facing the starting velocity vector.

**Syntax**

```
bool GetIsParticleInitialRotationFromInitialVelocity() 
```

### SetIsParticleInitialRotationFromInitialVelocity

Assigns whether a particle starts oriented with its top facing the starting velocity vector.

**Syntax**

```
void SetIsParticleInitialRotationFromInitialVelocity(bool initialRotationFromVelocity)
```

### GetParticleInitialRotation

Gives back, in degrees clockwise from straight up, the starting rotation.

**Syntax**

```
float GetParticleInitialRotation()
```

### SetParticleInitialRotation

Assigns, in degrees clockwise from straight up, the starting rotation.

**Syntax**

```
void SetParticleInitialRotation(float particleInitialRotation)
```

### GetParticleInitialRotationVariation

Gives back, in degrees clockwise from straight up, the spread in starting rotation.

**Syntax**

```
float GetParticleInitialRotationVariation()
```


Prerequisites: [owning UiParticleEmitterBus context](get-is-emitting.md).
