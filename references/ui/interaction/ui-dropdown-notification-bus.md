# UiDropdownNotificationBus: UiDropdownNotificationBus, OnDropdownExpanded, OnDropdownCollapsed, OnDropdownValueChanged

<a id="source-uidropdownnotificationbus"></a> <a id="source-ondropdownexpanded"></a> <a id="source-ondropdowncollapsed"></a> <a id="source-ondropdownvaluechanged"></a>

Handles notifications for the `UiDropdownComponent`.

### OnDropdownExpanded

Signals that the dropdown opened out.

**Syntax**

```
void OnDropdownExpanded()
```

### OnDropdownCollapsed

Signals that the dropdown closed.

**Syntax**

```
void OnDropdownCollapsed()
```

### OnDropdownValueChanged

Signals that an option got chosen.

**Syntax**

```
void OnDropdownValueChanged(AZ::EntityId option)
```
