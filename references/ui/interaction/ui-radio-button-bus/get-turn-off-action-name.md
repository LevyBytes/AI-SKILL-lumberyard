# UiRadioButtonBus: GetTurnOffActionName, SetTurnOffActionName, GetChangedActionName, SetChangedActionName

<a id="source-getturnoffactionname"></a> <a id="source-setturnoffactionname"></a> <a id="source-getchangedactionname"></a> <a id="source-setchangedactionname"></a>

Gives back the action fired once the radio button is cleared.

**Syntax**

```
const AZStd::string & GetTurnOffActionName() 
```

### SetTurnOffActionName

Assigns the action fired once the radio button is cleared.

**Syntax**

```
void SetTurnOffActionName(const AZStd::string & actionName)
```

### GetChangedActionName

Gives back the action fired whenever the radio button's value changes.

**Syntax**

```
AZStd::string & GetChangedActionName()
```

### SetChangedActionName

Assigns the action fired whenever the radio button's value changes.

**Syntax**

```
void SetChangedActionName(const AZStd::string& actionName)
```


Prerequisites: [owning command, object or section context](get-state.md).
