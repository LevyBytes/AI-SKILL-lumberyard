# UiScrollBoxNotificationBus: UiScrollBoxNotificationBus, OnScrollOffsetChanged, OnScrollOffsetChanging

<a id="source-uiscrollboxnotificationbus"></a> <a id="source-onscrolloffsetchanged"></a> <a id="source-onscrolloffsetchanging"></a>

Carries notifications about scroll offset changes on the `UiScrollBoxComponent`.

### OnScrollOffsetChanged

Invoked once the scroll offset has changed.

**Syntax**

```
void OnScrollOffsetChanged(AZ::Vector2 newScrollOffset)
```

### OnScrollOffsetChanging

Invoked while the scroll offset is changing.

**Syntax**

```
void OnScrollOffsetChanging(AZ::Vector2 newScrollOffset)
```
