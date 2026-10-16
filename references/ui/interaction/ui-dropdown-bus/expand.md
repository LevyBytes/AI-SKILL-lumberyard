# UiDropdownBus

<a id="source-expand"></a> <a id="source-collapse"></a> <a id="source-getexpandedactionname"></a> <a id="source-setexpandedactionname"></a> <a id="source-getcollapsedactionname"></a> <a id="source-setcollapsedactionname"></a> <a id="source-getoptionselectedactionname"></a> <a id="source-setoptionselectedactionname"></a>

Opens out the dropdown menu.

**Syntax**

```
void Expand()
```

### Collapse

Closes the dropdown menu.

**Syntax**

```
void Collapse()
```

### GetExpandedActionName

Hands back the name of the action sent once the dropdown opens out.

**Syntax**

```
const LyShine::ActionName& GetExpandedActionName()
```

### SetExpandedActionName

Defines the name of the action sent once the dropdown opens out.

**Syntax**

```
void SetExpandedActionName(const LyShine::ActionName& actionName)
```

### GetCollapsedActionName

Hands back the name of the action sent once the dropdown closes.

**Syntax**

```
const LyShine::ActionName& GetCollapsedActionName()
```

### SetCollapsedActionName

Defines the name of the action sent once the dropdown closes.

**Syntax**

```
void SetCollapsedActionName(const LyShine::ActionName& actionName)
```

### GetOptionSelectedActionName

Hands back the name of the action sent once the dropdown's value changes.

**Syntax**

```
const LyShine::ActionName& GetOptionSelectedActionName()
```

### SetOptionSelectedActionName

Defines the name of the action sent once the dropdown's value changes.

**Syntax**

```
void SetOptionSelectedActionName(const LyShine::ActionName& actionName)
```


Prerequisites: [owning command, object or section context](get-value.md).
