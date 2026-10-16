# UiTextInputNotificationBus: UiTextInputNotificationBus, OnTextInputChange, OnTextInputEndEdit, OnTextInputEnter

<a id="source-uitextinputnotificationbus"></a> <a id="source-ontextinputchange"></a> <a id="source-ontextinputendedit"></a> <a id="source-ontextinputenter"></a>

Handles notification servicing for the `UiTextInputComponent`.

### OnTextInputChange

Invoked whenever a character is added, removed, or altered.

**Syntax**

```
void OnTextInputChange(const AZStd::string& textString)
```

### OnTextInputEndEdit

Invoked once text editing finishes.

**Syntax**

```
void OnTextInputEndEdit(const AZStd::string& textString)
```

### OnTextInputEnter

Invoked once **Enter** is pressed on the keyboard.

**Syntax**

```
void OnTextInputEnter(const AZStd::string& textString)
```
