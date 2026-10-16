# UiRadioButtonBus

<a id="source-uiradiobuttonbus"></a> <a id="source-getstate"></a> <a id="source-getgroup"></a> <a id="source-getcheckedentity"></a> <a id="source-setcheckedentity"></a> <a id="source-getuncheckedentity"></a> <a id="source-setuncheckedentity"></a> <a id="source-getturnonactionname"></a> <a id="source-setturnonactionname"></a>

Handles message servicing for the `UiRadioButtonComponent`.

### GetState

Gives back the radio button's state: true when selected, false otherwise.

**Syntax**

```
bool GetState()
```

### GetGroup

Gives back the group the radio button belongs to.

**Syntax**

```
AZ::EntityId GetGroup()
```

### GetCheckedEntity

Gives back the child element shown while the radio button is selected.

**Syntax**

```
AZ::EntityId GetCheckedEntity()
```

### SetCheckedEntity

Assigns the child element to show while the radio button is selected.

**Syntax**

```
void SetCheckedEntity(AZ::EntityId entityId)
```

### GetUncheckedEntity

Gives back the child element shown while the radio button is cleared.

**Syntax**

```
AZ::EntityId GetUncheckedEntity()
```

### SetUncheckedEntity

Assigns the child element to show while the radio button is cleared.

**Syntax**

```
void SetUncheckedEntity(AZ::EntityId entityId)
```

### GetTurnOnActionName

Gives back the name of the action fired once the radio button is selected.

**Syntax**

```
const AZStd::string& GetTurnOnActionName()
```

### SetTurnOnActionName

Assigns the action fired once the radio button is selected.

**Syntax**

```
void SetTurnOnActionName(const AZStd::string & actionName)
```
