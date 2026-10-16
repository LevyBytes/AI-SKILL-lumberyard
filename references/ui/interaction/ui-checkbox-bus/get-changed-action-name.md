# UiCheckboxBus

<a id="source-uicheckboxbus"></a> <a id="source-getchangedactionname"></a> <a id="source-getcheckedentity"></a> <a id="source-getstate"></a> <a id="source-getturnoffactionname"></a> <a id="source-getturnonactionname"></a> <a id="source-getuncheckedentity"></a> <a id="source-setchangedactionname"></a> <a id="source-setcheckedentity"></a>

Handles messages for the `UiCheckboxComponent`.

### GetChangedActionName

Hands back the action that fires whenever the check box value changes.

**Syntax**

```
AZStd::string & GetChangedActionName()
```

### GetCheckedEntity

Hands back the child element displayed while the check box is selected.

**Syntax**

```
AZ::EntityId GetCheckedEntity()
```

### GetState

Hands back the check box's state. True when selected; false otherwise.

**Syntax**

```
bool GetState()
```

### GetTurnOffActionName

Hands back the action that fires when the check box is cleared.

**Syntax**

```
const AZStd::string & GetTurnOffActionName() 
```

### GetTurnOnActionName

Hands back the name of the action that fires when the check box gets selected.

**Syntax**

```
const AZStd::string& GetTurnOnActionName()
```

### GetUncheckedEntity

Hands back the child element displayed while the check box is cleared.

**Syntax**

```
AZ::EntityId GetUncheckedEntity()
```

### SetChangedActionName

Defines the action that fires whenever the check box value changes.

**Syntax**

```
void SetChangedActionName(const AZStd::string& actionName)
```

### SetCheckedEntity

Defines the child element to display while the check box is selected.

**Syntax**

```
void SetCheckedEntity(AZ::EntityId entityId)
```
