# UiButtonBus: UiButtonBus, GetOnClickActionName, SetOnClickActionName

<a id="source-uibuttonbus"></a> <a id="source-getonclickactionname"></a> <a id="source-setonclickactionname"></a>

Handles messages for the `UiButtonComponent`.

### GetOnClickActionName

Hands back the action that fires when the button is released.

**Syntax**

```
AZStd::string UiButtonBus::GetOnClickActionName()
```

### SetOnClickActionName

Defines the action that fires when the button is released.

**Syntax**

```
void UiButtonBus::SetOnClickActionName(const AZStd::string& actionName)
```
