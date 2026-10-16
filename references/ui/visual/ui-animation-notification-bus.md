# UiAnimationNotificationBus: UiAnimationNotificationBus, OnUiAnimationEvent

<a id="source-uianimationnotificationbus"></a> <a id="source-onuianimationevent"></a>

Handles animation notifications for the `UiCanvasComponent`.

### OnUiAnimationEvent

Reports the animation event tied to the named sequence.

**Syntax**

```
void OnUiAnimationEvent(eUiAnimationEvent uiAnimationEvent, AZStd::string animSequenceName)
```

The `eUiAnimationEvent` flag can take these values.

```
enum eUiAnimationEvent
    {
        eUiAnimationEvent_Started,
        eUiAnimationEvent_Stopped,
        eUiAnimationEvent_Aborted,
        eUiAnimationEvent_Updated
    };
```
