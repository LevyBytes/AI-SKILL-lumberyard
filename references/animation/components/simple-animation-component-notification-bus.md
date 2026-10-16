# SimpleAnimationComponentNotificationBus: SimpleAnimationComponentNotificationBus, OnAnimationStarted, OnAnimationStopped

<a id="source-simpleanimationcomponentnotificationbus"></a> <a id="source-onanimationstarted"></a> <a id="source-onanimationstopped"></a>

This EBus interface handles events emitted by the simple animation component.

### OnAnimationStarted

Tells every listener that an animation has begun on a layer.

**Syntax**

```
void OnAnimationStarted(const AnimatedLayer& animatedLayer)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| animatedLayer | AnimatedLayer | Specifies the name and parameters of the animation that was started. |

### OnAnimationStopped

Tells every listener that an animation has stopped on the given layer

**Syntax**

```
void OnAnimationStopped(const AnimatedLayer::LayerId animatedLayer)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| animatedLayer | AnimatedLayer::LayerId | Specifies the name and parameters of the animation that was stopped. |
