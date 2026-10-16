# UiScrollableNotificationBus: UiScrollableNotificationBus, OnScrollableValueChanged, OnScrollableValueChanging

<a id="source-uiscrollablenotificationbus"></a> <a id="source-onscrollablevaluechanged"></a> <a id="source-onscrollablevaluechanging"></a>

Carries notifications about scrollable value changes on the `UiScrollBoxComponent`.

### OnScrollableValueChanged

Invoked once the scroll value (0 - 1) has changed.

**Syntax**

```
void OnScrollableValueChanged(AZ::Vector2 value) 
```

### OnScrollableValueChanging

Invoked while the scroll value (0 - 1) is changing.

**Syntax**

```
void OnScrollableValueChanging(AZ::Vector2 value) 
```
