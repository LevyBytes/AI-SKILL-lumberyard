# UiParticleEmitterBus

<a id="source-setparticleheightvariation"></a> <a id="source-getparticlemovementcoordinatetype"></a> <a id="source-setparticlemovementcoordinatetype"></a> <a id="source-getparticleaccelerationmovementspace"></a> <a id="source-setparticleaccelerationmovementspace"></a> <a id="source-getparticleinitialvelocity"></a>

Assigns the spread in height across emitted particles.

**Syntax**

```
void SetParticleHeightVariation(float particleHeightVariation)
```

### GetParticleMovementCoordinateType

Gives back which coordinate system governs the motion of emitted particles.

**Syntax**

```
eUiParticleCoordinateType GetParticleMovementCoordinateType()
```

These are the choices for the movement space.

```
enum eUiParticleCoordinateType
    {
        eUiParticleCoordinateType_Cartesian,
        eUiParticleCoordinateType_Polar
    };
```

### SetParticleMovementCoordinateType

Assigns which coordinate system governs the motion of emitted particles.

**Syntax**

```
void SetParticleMovementCoordinateType(eUiParticleCoordinateType movementCoordinateType)
```

For the coordinate type choices, refer to `GetParticleMovementCoordinateType`.

### GetParticleAccelerationMovementSpace

Gives back which coordinate system governs particle acceleration.

**Syntax**

```
eUiParticleCoordinateType GetParticleAccelerationMovementSpace()
```

For the movement space choices, refer to `GetParticleMovementCoordinateType`.

### SetParticleAccelerationMovementSpace

Assigns which coordinate system governs particle acceleration.

**Syntax**

```
void SetParticleAccelerationMovementSpace(eUiParticleCoordinateType accelerationMovementSpace)
```

For the movement space choices, refer to `GetParticleMovementCoordinateType`.

### GetParticleInitialVelocity

Gives back the starting velocity of emitted particles. This applies only when the emitter is not controlling the emit direction.

**Syntax**

```
AZ::Vector2 GetParticleInitialVelocity()
```


Prerequisites: [owning UiParticleEmitterBus context](get-is-emitting.md).
