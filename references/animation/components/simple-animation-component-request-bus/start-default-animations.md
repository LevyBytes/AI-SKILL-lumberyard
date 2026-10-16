# SimpleAnimationComponentRequestBus

<a id="source-simpleanimationcomponentrequestbus"></a> <a id="source-startdefaultanimations"></a> <a id="source-startanimation"></a> <a id="source-startanimationbyname"></a> <a id="source-stopallanimations"></a>

Services offered by the Simple Animation component. This component delivers basic animation capability to the entity. Should the entity hold a mesh component to which a skinned mesh — a .chr or .cdf file — is attached, this component hands back a list of all the valid animations declared in the corresponding .chrparams file. It doesn't interact with Mannequin and is meant for lightweight environment or background animation.

### StartDefaultAnimations

Plays the default animations together with the default looping and speed values configured as part of the current component. Components can be set up with several layers each carrying defaults. The `StartDefaultAnimations` method kicks off playback for all of the component's default animations.

**Syntax**

```
SimpleAnimationComponentRequests::Result StartDefaultAnimations()
```

**Returns:** A `Result` indicating whether the animations were started successfully.

**Return Type:** `SimpleAnimationComponentRequests::Result`

**Default Return:** `SimpleAnimationComponentRequests::Result::Failure`

### StartAnimation

Begins playback of the animation on the given `animatedLayer.`

**Syntax**

```
SimpleAnimationComponentRequests::Result StartAnimation(const AnimatedLayer& animatedLayer)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| animatedLayer | AnimatedLayer | A layer configured with the animation that is to be played on it. |

**Returns:** A `Result` indicating whether the animation was started.

**Return Type:** `SimpleAnimationComponentRequests::Result`

**Default Return:** `SimpleAnimationComponentRequests::Result::Failure`

### StartAnimationByName

Plays whichever animation carries the given name.

**Syntax**

```
Result StartAnimationByName(const char* name, AnimatedLayer::LayerId layerId)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| name | char | The name of the animation to play. |
| layerId | AnimatedLayer::LayerId | The layer in which to play the animation |

**Returns:** A `Result` indicating whether the animation was started.

**Return Type:** `SimpleAnimationComponentRequests::Result`

**Default Return:** `SimpleAnimationComponentRequests::Result::Failure`

### StopAllAnimations

Halts every animation playing across all layers.

**Syntax**

```
Result StopAllAnimations()
```

**Returns:** A `Result` indicating whether all animations were stopped.

**Return Type:** `SimpleAnimationComponentRequests::Result`

**Default Return:** `SimpleAnimationComponentRequests::Result::Failure `
