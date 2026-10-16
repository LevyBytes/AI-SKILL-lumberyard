# UiCheckboxBus: SetState, SetTurnOffActionName, SetTurnOnActionName, SetUncheckedEntity, ToggleState

<a id="source-setstate"></a> <a id="source-setturnoffactionname"></a> <a id="source-setturnonactionname"></a> <a id="source-setuncheckedentity"></a> <a id="source-togglestate"></a>

Defines the check box's state. True when selected; false otherwise.

**Syntax**

```
void SetState(bool checked)
```

### SetTurnOffActionName

Defines the action that fires when the check box is cleared.

**Syntax**

```
void SetTurnOffActionName(const AZStd::string & actionName)
```

### SetTurnOnActionName

Defines the action that fires when the check box gets selected.

**Syntax**

```
void SetTurnOnActionName(const AZStd::string & actionName)
```

### SetUncheckedEntity

Defines the child element to display while the check box is cleared.

**Syntax**

```
void SetUncheckedEntity(AZ::EntityId entityId)
```

### ToggleState

Flips the check box's state.

**Syntax**

```
bool ToggleState()
```


Prerequisites: [owning section or bus context](get-changed-action-name.md).
