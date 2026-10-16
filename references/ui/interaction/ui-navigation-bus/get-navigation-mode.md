# UiNavigationBus: UiNavigationBus, GetNavigationMode, GetOnDownEntity, GetOnLeftEntity, GetOnRightEntity, GetOnUpEntity, SetNavigationMode

<a id="source-uinavigationbus"></a> <a id="source-getnavigationmode"></a> <a id="source-getondownentity"></a> <a id="source-getonleftentity"></a> <a id="source-getonrightentity"></a> <a id="source-getonupentity"></a> <a id="source-setnavigationmode"></a>

Handles navigation servicing for the `UIInteractableComponent`.

### GetNavigationMode

Gives back the navigation mode.

**Syntax**

```
eUiNavigationMode GetNavigationMode()
```

The choices available for `eUiNavigationMode` are listed here.

```
enum eUiNavigationMode
    {
        eUiNavigationMode_Automatic,
        eUiNavigationMode_Custom,
        eUiNavigationMode_None
    };
```

### GetOnDownEntity

Gives back the ID of the entity that gains focus on a down press.

**Syntax**

```
AZ::EntityId GetOnDownEntity()
```

### GetOnLeftEntity

Gives back the ID of the entity that gains focus on a left press.

**Syntax**

```
AZ::EntityId GetOnLeftEntity()
```

### GetOnRightEntity

Gives back the ID of the entity that gains focus on a right press.

**Syntax**

```
AZ::EntityId GetOnRightEntity()
```

### GetOnUpEntity

Gives back the ID of the entity that gains focus on an up press.

**Syntax**

```
AZ::EntityId GetOnUpEntity()
```

### SetNavigationMode

Assigns the navigation mode.

**Syntax**

```
void SetNavigationMode(eUiNavigationMode navigationMode)
```
