# DecalComponentRequestBus: DecalComponentRequestBus, SetVisibility, Show, Hide

<a id="source-decalcomponentrequestbus"></a> <a id="source-setvisibility"></a> <a id="source-show"></a> <a id="source-hide"></a>

The messages routed through this EBus interface are handled by the Decal component.

### SetVisibility

Sets whether the decal is shown.

**Syntax**

```
void SetVisibility(bool visible)
```

****

| Parameter | Type | Description |
| --- | --- | --- |
| visible | bool | Pass true to show the decal, or false to conceal it. |

### Show

Reveals the decal.

**Syntax**

```
void Show()
```

### Hide

Conceals the decal.

**Syntax**

```
void Hide()
```
