# Infinite Ocean Component Request Bus Interface

<a id="source-animationwinddirection-and-animationwindspeed"></a> <a id="source-animationwavesspeed-animationwavessize-and-animationwavesamount"></a> <a id="source-reflectresolutionscale"></a>

Dials in the ocean wind's heading and speed.

**Parameters**
Type: Float

**Return**
Type: Float

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetAnimationWindDirection(float)
OceanEnvironmentRequestBus.Broadcast.GetAnimationWindDirection()
OceanEnvironmentRequestBus.Broadcast.SetAnimationWindSpeed(float)
OceanEnvironmentRequestBus.Broadcast.GetAnimationWindSpeed()
```

### AnimationWavesSpeed, AnimationWavesSize, and AnimationWavesAmount

Sets the ocean waves' animation parameters, including speed, size, and amount.

**Parameters**
Type: Float

**Return**
Type: Float

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetAnimationWavesSpeed(float)
OceanEnvironmentRequestBus.Broadcast.GetAnimationWavesSpeed()
OceanEnvironmentRequestBus.Broadcast.SetAnimationWavesSize(float)
OceanEnvironmentRequestBus.Broadcast.GetAnimationWavesSize()
OceanEnvironmentRequestBus.Broadcast.SetAnimationWavesAmount(float)
OceanEnvironmentRequestBus.Broadcast.GetAnimationWavesAmount()
```

### ReflectResolutionScale

Sets how much of the screen resolution goes toward rendering ocean reflections.

**Parameters**
Type: Float

**Return**
Type: Float

**Scriptable**
Yes

**Example**

```
OceanEnvironmentRequestBus.Broadcast.SetReflectResolutionScale(float)
OceanEnvironmentRequestBus.Broadcast.GetReflectResolutionScale()
```


Prerequisites: [owning Infinite Ocean Component Request Bus Interface context](lua-scripting.md).
