# UiDropdownOptionBus: UiDropdownOptionBus, GetOwningDropdown, SetOwningDropdown, GetTextElement, SetTextElement, GetIconElement, SetIconElement

<a id="source-uidropdownoptionbus"></a> <a id="source-getowningdropdown"></a> <a id="source-setowningdropdown"></a> <a id="source-gettextelement-1"></a> <a id="source-settextelement-1"></a> <a id="source-geticonelement-1"></a> <a id="source-seticonelement-1"></a>

Handles messages for the `UiDropdownOptionComponent`.

### GetOwningDropdown

Hands back the owning dropdown that gets updated once this dropdown option is chosen.

**Syntax**

```
AZ::EntityId GetOwningDropdown()
```

### SetOwningDropdown

Defines the owning dropdown that gets updated once this dropdown option is chosen.

**Syntax**

```
void SetOwningDropdown(AZ::EntityId owningDropdown)
```

### GetTextElement

Hands back the text element used to show this dropdown option's text.

**Syntax**

```
AZ::EntityId GetTextElement()
```

### SetTextElement

Defines the text element used to show this dropdown option's text.

**Syntax**

```
void SetTextElement(AZ::EntityId textElement)
```

### GetIconElement

Hands back the icon element used to show this dropdown option's icon.

**Syntax**

```
AZ::EntityId GetIconElement()
```

### SetIconElement

Defines the icon element used to show this dropdown option's icon.

**Syntax**

```
void SetIconElement(AZ::EntityId iconElement)
```
