# UiFlipbookAnimationNotificationBus: UiFlipbookAnimationNotificationBus, OnAnimationStarted, OnAnimationStopped, OnLoopSequenceCompleted

<a id="source-uiflipbookanimationnotificationbus"></a> <a id="source-onanimationstarted"></a> <a id="source-onanimationstopped"></a> <a id="source-onloopsequencecompleted"></a>

Tells listeners about the noteworthy events around the `UIFlipbookAnimationComponent`.

### OnAnimationStarted

The flipbook animation has started playing.

**Syntax**

```
void OnAnimationStarted()
```

### OnAnimationStopped

The flipbook animation has stopped playing.

**Syntax**

```
void OnAnimationStopped()
```

### OnLoopSequenceCompleted

The flipbook animation has wrapped up one loop iteration. This fires only when the flipbook animation's **Loop Type** is set to something other than **None**.

With **Linear** loops, it fires once the **End Frame** is shown.

With **Ping Pong** loops, it fires once either the **Start Frame** or **End Frame** is shown (which one depends on the loop's current direction).

**Syntax**

```
void OnLoopSequenceCompleted()
```
