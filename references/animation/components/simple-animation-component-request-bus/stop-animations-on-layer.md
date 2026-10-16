# SimpleAnimationComponentRequestBus: StopAnimationsOnLayer, SetPlaybackSpeed

<a id="source-stopanimationsonlayer"></a> <a id="source-setplaybackspeed"></a>

Halts whatever animation is currently playing on the given layer.

**Syntax**

```
Result StopAnimationsOnLayer(AnimatedLayer::LayerId layerId, float blendOutTime)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| layerId | AnimatedLayer::LayerId | Identifier for the layer that is to stop its animation (0 - AnimatedLayer::s_maxActiveAnimatedLayers) |
| blendOutTime | float | Time that the animations take to blend out. |

**Returns:** A `Result` indicating whether the animation on the indicated layer was stopped.

**Return Type:** `SimpleAnimationComponentRequests::Result`

**Default Return:** `SimpleAnimationComponentRequests::Result::Failure`

### SetPlaybackSpeed

Alters the playback speed of a given layer.

**Syntax**

```
Result SetPlaybackSpeed(AnimatedLayer::LayerId layerId, float playbackSpeed)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| layerId | AnimatedLayer::LayerId | Identifier for the layer whose speed should be changed. |
| playbackSpeed | float | The playback speed. |

**Returns:** A `Result` indicating whether the animation on the indicated layer was updated or not. A failure likely indicated that no animation is playing on the specified layer.

**Return Type:** `SimpleAnimationComponentRequests::Result`

**Default Return:** `SimpleAnimationComponentRequests::Result::Failure`


Prerequisites: [owning SimpleAnimationComponentRequestBus context](start-default-animations.md).
