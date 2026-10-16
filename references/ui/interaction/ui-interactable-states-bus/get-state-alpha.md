# UiInteractableStatesBus

<a id="source-uiinteractablestatesbus"></a> <a id="source-getstatealpha"></a> <a id="source-getstatecolor"></a> <a id="source-getstatefonteffectindex"></a> <a id="source-getstatefontpathname"></a> <a id="source-getstatespritepathname"></a> <a id="source-hasstatealpha"></a>

Handles state servicing for the `UiInteractableComponent`.

### GetStateAlpha

Gives back the alpha applied to the chosen target while the interactable element sits in the chosen state.

**Syntax**

```
float GetStateAlpha(eUiInteractableState state, AZ::EntityId target)
```

### GetStateColor

Gives back the color applied to the chosen target while the interactable element sits in the chosen state.

**Syntax**

```
AZ::Color GetStateColor(eUiInteractableState state, AZ::EntityId target)
```

The choices available for `eUiInteractableState` are listed here.

```
enum eUiInteractableState
    {
        eUiInteractableState_Normal,
        eUiInteractableState_Hover,
        eUiInteractableState_Pressed,
        eUiInteractableState_Disabled
    };
```

### GetStateFontEffectIndex

Gives back the font effect applied to the chosen target while the interactable element sits in the chosen state.

**Syntax**

```
unsigned int GetStateFontEffectIndex(eUiInteractableState state, AZ::EntityId target)
```

### GetStateFontPathname

Gives back the font path applied to the chosen target while the interactable element sits in the chosen state.

**Syntax**

```
AZStd::string GetStateFontPathname(eUiInteractableState state, AZ::EntityId target)
```

### GetStateSpritePathname

Gives back the sprite path applied to the chosen target while the interactable element sits in the chosen state.

**Syntax**

```
AZStd::string GetStateSpritePathname(eUiInteractableState state, AZ::EntityId target)
```

### HasStateAlpha

Gives back true when the interactable element carries an alpha action for the given state-and-target pair.

**Syntax**

```
bool HasStateAlpha(eUiInteractableState state, AZ::EntityId target)
```
