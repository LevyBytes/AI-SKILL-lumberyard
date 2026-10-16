# UiScrollerBus: UiScrollerBus, GetOrientation, GetValue, GetValueChangedActionName, GetValueChangingActionName, SetOrientation, SetValue

<a id="source-uiscrollerbus"></a> <a id="source-getorientation"></a> <a id="source-getvalue"></a> <a id="source-getvaluechangedactionname"></a> <a id="source-getvaluechangingactionname"></a> <a id="source-setorientation"></a> <a id="source-setvalue"></a>

Handles scrolling servicing for the `UiScrollBarComponent`.

### GetOrientation

Gives back the scroller's orientation.

**Syntax**

```
eUiScrollerOrientation GetOrientation()
```

These are the choices for `eUiScrollerOrientation`.

```
enum eUiScrollerOrientation
    {
        eUiScrollerOrientation_Horizontal,
        eUiScrollerOrientation_Vertical
    };
```

### GetValue

Gives back the scroller's current value (0 - 1).

**Syntax**

```
float GetValue()
```

### GetValueChangedActionName

Gives back the name of the action fired once the value has changed.

**Syntax**

```
const AZStd::string& GetValueChangedActionName() 
```

### GetValueChangingActionName

Gives back the name of the action fired while the value is in the middle of changing.

**Syntax**

```
AZStd::string& GetValueChangingActionName() 
```

### SetOrientation

Assigns the scroller's orientation.

**Syntax**

```
SetOrientation(eUiScrollerOrientation orientation) 
```

For the `eUiScrollerOrientation` choices, refer to [GetOrientation](get-orientation.md).

### SetValue

Assigns the scroller's value (0 - 1).

**Syntax**

```
void SetValue(float value)
```
