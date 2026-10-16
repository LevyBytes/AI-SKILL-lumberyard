# UiInteractableStatesBus: HasStateColor, HasStateFont, HasStateSprite, SetStateAlpha, SetStateColor, SetStateFont, SetStateSpritePathname

<a id="source-hasstatecolor"></a> <a id="source-hasstatefont"></a> <a id="source-hasstatesprite"></a> <a id="source-setstatealpha"></a> <a id="source-setstatecolor"></a> <a id="source-setstatefont"></a> <a id="source-setstatespritepathname"></a>

Gives back true when the interactable element carries a color action for the given state-and-target pair.

**Syntax**

```
bool HasStateColor(eUiInteractableState state, AZ::EntityId target)
```

### HasStateFont

Gives back true when the interactable element carries a font action for the given state-and-target pair.

**Syntax**

```
bool HasStateFont(eUiInteractableState state, AZ::EntityId target)
```

### HasStateSprite

Gives back true when the interactable element carries a sprite action for the given state-and-target pair.

**Syntax**

```
bool HasStateSprite(eUiInteractableState state, AZ::EntityId target)
```

### SetStateAlpha

Assigns the alpha used for the chosen target while the interactable element sits in the chosen state. Should an alpha action already exist for that state-and-target pair, `SetStateAlpha` swaps it out.

**Syntax**

```
void SetStateAlpha(eUiInteractableState state, AZ::EntityId target, float alpha)
```

### SetStateColor

Assigns the color used for the chosen target while the interactable element sits in the chosen state. Should a color action already exist for the current state-and-target pair, `SetStateColor` swaps it out.

**Syntax**

```
void SetStateColor(eUiInteractableState state, AZ::EntityId target, const AZ::Color& color)
```

### SetStateFont

Assigns the font used for the chosen target while the interactable element sits in the chosen state. Should a font action already exist for that state-and-target pair, `SetStateFont` swaps it out.

**Syntax**

```
void SetStateFont(eUiInteractableState state, AZ::EntityId target, const AZStd::string& fontPathname, unsigned int fontEffectIndex)
```

### SetStateSpritePathname

Assigns the sprite path used for the chosen target while the interactable element sits in the chosen state. Should a sprite action already exist for that state-and-target pair, `SetStateSpritePathname` swaps it out.

**Syntax**

```
void SetStateSpritePathname(eUiInteractableState state, AZ::EntityId target, const AZStd::string& spritePath) 
```


Prerequisites: [owning section or bus context](get-state-alpha.md).
