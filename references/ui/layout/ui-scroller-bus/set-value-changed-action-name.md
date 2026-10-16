# UiScrollerBus: SetValueChangedActionName, SetValueChangingActionName

<a id="source-setvaluechangedactionname"></a> <a id="source-setvaluechangingactionname"></a>

Assigns the action fired once the value has changed.

**Syntax**

```
void SetValueChangedActionName(const AZStd::string& actionName)
```

### SetValueChangingActionName

Assigns the name of the action fired while the value is in the middle of changing.

**Syntax**

```
void SetValueChangingActionName(const AZStd::string& actionName)
```

Prerequisites: [owning section or bus context](get-orientation.md).
