# UiTextInputBus

<a id="source-gettext"></a> <a id="source-gettextcursorcolor"></a> <a id="source-gettextentity"></a> <a id="source-gettextselectioncolor"></a> <a id="source-setchangeaction"></a> <a id="source-setcursorblinkinterval"></a> <a id="source-setendeditaction"></a> <a id="source-setenteraction"></a>

Gives back the text string the element is showing or editing.

**Syntax**

```
AZStd::string GetText()
```

### GetTextCursorColor

Gives back the color applied to the text cursor.

**Syntax**

```
AZ::Color GetTextCursorColor()
```

### GetTextEntity

Gives back the text element.

**Syntax**

```
AZ::EntityId GetTextEntity()
```

### GetTextSelectionColor

Gives back the color applied to the text background while it is selected.

**Syntax**

```
AZ::Color GetTextSelectionColor()
```

### SetChangeAction

Assigns the action fired once the text changes.

**Syntax**

```
void SetChangeAction(const AZStd::string& actionName)
```

### SetCursorBlinkInterval

Assigns the text input's cursor blink interval.

**Syntax**

```
void SetCursorBlinkInterval(float interval)
```

### SetEndEditAction

Assigns the action fired once text editing wraps up.

**Syntax**

```
void SetEndEditAction(const AZStd::string& actionName)
```

### SetEnterAction

Assigns the action fired once enter is pressed.

**Syntax**

```
void SetEnterAction(const AZStd::string& actionName)
```


Prerequisites: [owning section or bus context](get-change-action.md).
