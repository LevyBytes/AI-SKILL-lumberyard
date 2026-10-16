# UiDropdownBus

<a id="source-getcollapseonoutsideclick"></a> <a id="source-setcollapseonoutsideclick"></a> <a id="source-getexpandedparentid"></a> <a id="source-setexpandedparentid"></a> <a id="source-gettextelement"></a> <a id="source-settextelement"></a> <a id="source-geticonelement"></a> <a id="source-seticonelement"></a>

Hands back whether this dropdown closes once the user clicks elsewhere.

**Syntax**

```
bool GetCollapseOnOutsideClick()
```

### SetCollapseOnOutsideClick

Chooses whether this dropdown closes once the user clicks elsewhere.

**Syntax**

```
void SetCollapseOnOutsideClick(bool collapseOnOutsideClick)
```

### GetExpandedParentId

Hands back the element the dropdown content attaches under when opened out (the root element by default).

**Syntax**

```
AZ::EntityId GetExpandedParentId() 
```

### SetExpandedParentId

Defines the element the dropdown content attaches under when opened out.

**Syntax**

```
void SetExpandedParentId(AZ::EntityId expandedParentId)
```

### GetTextElement

Hands back the text element that shows the text of whichever option is currently chosen.

**Syntax**

```
bool GetCollapseOnOutsideClick()
```

### SetTextElement

Defines the text element that shows the text of whichever option is currently chosen.

**Syntax**

```
void SetTextElement(AZ::EntityId textElement)
```

### GetIconElement

Hands back the icon element that shows the icon of whichever option is currently chosen.

**Syntax**

```
AZ::EntityId GetIconElement()
```

### SetIconElement

Defines the icon element that shows the icon of whichever option is currently chosen.

**Syntax**

```
void SetIconElement(AZ::EntityId iconElement)
```


Prerequisites: [owning command, object or section context](get-value.md).
