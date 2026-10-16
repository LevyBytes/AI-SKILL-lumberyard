# UiDropdownBus: UiDropdownBus, GetValue, SetValue, GetContent, SetContent, GetExpandOnHover, SetExpandOnHover, GetWaitTime, SetWaitTime

<a id="source-uidropdownbus"></a> <a id="source-getvalue"></a> <a id="source-setvalue"></a> <a id="source-getcontent"></a> <a id="source-setcontent"></a> <a id="source-getexpandonhover"></a> <a id="source-setexpandonhover"></a> <a id="source-getwaittime"></a> <a id="source-setwaittime"></a>

Handles messages for the `UiDropdownComponent`.

### GetValue

Hands back the dropdown's value, which is whichever option was last chosen.

**Syntax**

```
AZ::EntityId GetValue()
```

### SetValue

Assigns the dropdown's value by hand.

**Syntax**

```
void SetValue(AZ::EntityId value)
```

### GetContent

Hands back the content element that this dropdown opens out.

**Syntax**

```
AZ::EntityId GetContent()
```

### SetContent

Defines the content element that this dropdown opens out.

**Syntax**

```
void SetContent(AZ::EntityId content)
```

### GetExpandOnHover

Hands back whether this dropdown opens out by itself on hover.

**Syntax**

```
bool GetExpandOnHover()
```

### SetExpandOnHover

Chooses whether this dropdown opens out by itself on hover.

**Syntax**

```
void SetExpandOnHover(bool expandOnHover)
```

### GetWaitTime

Hands back the delay before opening out on hover and closing on exit.

**Syntax**

```
float GetWaitTime()
```

### SetWaitTime

Defines the delay before opening out on hover and closing on exit.

**Syntax**

```
void SetWaitTime(float waitTime)
```
