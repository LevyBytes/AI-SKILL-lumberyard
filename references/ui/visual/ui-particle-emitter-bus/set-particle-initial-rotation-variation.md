# UiParticleEmitterBus

<a id="source-setparticleinitialrotationvariation"></a> <a id="source-getparticlerotationspeed"></a> <a id="source-setparticlerotationspeed"></a> <a id="source-getparticlerotationspeedvariation"></a> <a id="source-setparticlerotationspeedvariation"></a> <a id="source-getparticlecolor"></a> <a id="source-setparticlecolor"></a> <a id="source-getparticlecolorbrightnessvariation"></a>

Assigns, in degrees clockwise from straight up, the spread in starting rotation.

**Syntax**

```
void SetParticleInitialRotation(float particleInitialRotationVariation)
```

### GetParticleRotationSpeed

Gives back, in degrees clockwise per second, how fast emitted particles rotate.

**Syntax**

```
float GetParticleRotationSpeed()
```

### SetParticleRotationSpeed

Assigns, in degrees clockwise per second, how fast emitted particles rotate.

**Syntax**

```
void SetParticleRotationSpeed(float rotationSpeed) 
```

### GetParticleRotationSpeedVariation

Gives back, in degrees clockwise per second, the spread in rotation speed across emitted particles.

**Syntax**

```
float GetParticleRotationSpeedVariation()
```

### SetParticleRotationSpeedVariation

Assigns, in degrees clockwise per second, the spread in rotation speed across emitted particles.

**Syntax**

```
void SetParticleRotationSpeedVariation(float rotationSpeedVariation)
```

### GetParticleColor

Gives back the color of emitted particles.

**Syntax**

```
AZ::Color GetParticleColor()
```

### SetParticleColor

Assigns the color of emitted particles.

**Syntax**

```
void SetParticleColor(AZ::Color particleColor)
```

### GetParticleColorBrightnessVariation

Gives back, within the range [0,1], the spread in color brightness across emitted particles.

**Syntax**

```
float GetParticleColorBrightnessVariation()
```


Prerequisites: [owning UiParticleEmitterBus context](get-is-emitting.md).
