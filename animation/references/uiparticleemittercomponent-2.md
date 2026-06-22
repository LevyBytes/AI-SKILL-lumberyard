# Uiparticleemittercomponent (part 2)

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

**Syntax**

```
bool GetIsSpriteSheetAnimated()
```

### SetIsSpriteSheetAnimated

Assigns whether each particle's sprite sheet cell index advances over time.

**Syntax**

```
void SetIsSpriteSheetAnimated(bool spriteSheetAnimated)
```

### GetIsSpriteSheetAnimationLooped

Gives back whether the sprite sheet cell animation loops.

**Syntax**

```
bool GetIsSpriteSheetAnimationLooped()
```

### SetIsSpriteSheetAnimationLooped

Assigns whether the sprite sheet cell animation loops.

**Syntax**

```
void SetIsSpriteSheetAnimationLooped(bool spriteSheetAnimationLooped)
```

### GetIsSpriteSheetIndexRandom

Gives back whether the starting sprite-sheet index is picked at random.

**Syntax**

```
bool GetIsSpriteSheetIndexRandom()
```

### SetIsSpriteSheetIndexRandom

Assigns whether the starting sprite-sheet index is picked at random.

**Syntax**

```
void SetIsSpriteSheetIndexRandom(bool spriteSheetIndexRandom)
```

### GetSpriteSheetCellIndex

Gives back which sprite-sheet index emitted particles use.

**Syntax**

```
int GetSpriteSheetCellIndex()
```

### SetSpriteSheetCellIndex

Assigns which sprite-sheet index emitted particles use.

**Syntax**

```
void SetSpriteSheetCellIndex(int spriteSheetIndex)
```

### GetSpriteSheetCellEndIndex

Gives back the end index of the sprite-sheet cell range used for sprite-sheet animation or random index picking.

**Syntax**

```
int GetSpriteSheetCellEndIndex()
```

### SetSpriteSheetCellEndIndex

Assigns the end index of the sprite-sheet cell range used for sprite-sheet animation or random index picking.

**Syntax**

```
void SetSpriteSheetCellEndIndex(int spriteSheetEndIndex)
```

### GetSpriteSheetFrameDelay

Gives back, in seconds, the delay separating each sprite-sheet frame.

**Syntax**

```
float GetSpriteSheetFrameDelay()
```

### SetSpriteSheetFrameDelay

Assigns, in seconds, the delay separating each sprite-sheet frame.

**Syntax**

```
void SetSpriteSheetFrameDelay(float spriteSheetFrameDelay)
```

### GetIsParticleAspectRatioLocked

Gives back whether emitted particles keep their width and height locked to the current aspect ratio.

**Syntax**

```
bool GetIsParticleAspectRatioLocked()
```

### SetIsParticleAspectRatioLocked

Assigns whether emitted particles keep their width and height locked to the current aspect ratio.

**Syntax**

```
void SetIsParticleAspectRatioLocked(bool aspectRatioLocked)
```

### GetParticlePivot

Gives back the particle pivot, ranging from (0,0) at the top left through (1,1) at the bottom right.

**Syntax**

```
AZ::Vector2 GetParticlePivot()
```

### SetParticlePivot

Assigns the particle pivot, ranging from (0,0) at the top left through (1,1) at the bottom right.

**Syntax**

```
void SetParticlePivot(AZ::Vector2 particlePivot)
```

### GetParticleSize

Gives back how large the emitted particles are.

**Syntax**

```
AZ::Vector2 GetParticleSize()
```

### SetParticleSize

Assigns how large the emitted particles are.

**Syntax**

```
void SetParticleSize(AZ::Vector2 particleSize)
```

### GetParticleWidth

Gives back how wide the emitted particles are.

**Syntax**

```
float GetParticleWidth()
```

### SetParticleWidth

Assigns how wide the emitted particles are.

**Syntax**

```
void SetParticleWidth(float particleWidth)
```

### GetParticleWidthVariation

Gives back the spread in width across emitted particles.

**Syntax**

```
float GetParticleWidthVariation()
```

### SetParticleWidthVariation

Assigns the spread in width across emitted particles.

**Syntax**

```
void SetParticleWidthVariation(float particleWidthVariation)
```

### GetParticleHeight

Gives back how tall the emitted particles are.

**Syntax**

```
float GetParticleHeight()
```

### SetParticleHeight

Assigns how tall the emitted particles are.

**Syntax**

```
void SetParticleHeight(float particleHeight)
```

### GetParticleHeightVariation

Gives back the spread in height across emitted particles.

**Syntax**

```
float GetParticleHeightVariation()
```

### SetParticleHeightVariation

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

### SetParticleInitialVelocity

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

### SetParticleAcceleration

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

### SetParticleInitialRotationVariation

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

### SetParticleColorBrightnessVariation

Assigns, within the range [0,1], the spread in color brightness across emitted particles.

**Syntax**

```
void SetParticleColorBrightnessVariation(float brightnessVariation)
```

### GetParticleColorTintVariation

Gives back, within the range [0,1], the spread in color tint across emitted particles.

**Syntax**

```
float GetParticleColorTintVariation()
```

### SetParticleColorTintVariation

Assigns, within the range [0,1], the spread in color tint across emitted particles.

**Syntax**

```
void SetParticleColorTintVariation(float tintVariation)
```

### GetParticleAlpha

Gives back, within the range [0,1], the alpha of emitted particles.

**Syntax**

```
float GetParticleAlpha()
```

### SetParticleAlpha

Assigns, within the range [0,1], the alpha of emitted particles.

**Syntax**

```
void SetParticleAlpha(float particleAlpha)
```
