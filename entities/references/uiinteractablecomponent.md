# Uiinteractablecomponent, Uilayout, Uilayoutfittercomponent, Uimaskcomponent ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: UIInteractableComponent; UiLayout; UILayoutFitterComponent; UIMaskComponent; UIScrollBarComponent.

## UIInteractableComponent

### UIInteractableComponent

Manages elements that react to input from the user.

### UiInteractableBus

Handles message servicing for the `UiInteractableComponent`.

### GetIsAutoActivationEnabled

Gives back true when automatic activation is turned on, and false when it is not.

**Syntax**

```
bool GetIsAutoActivationEnabled ()
```

### IsHandlingEvents

Gives back true when event handling is turned on, and false when it is not.

**Syntax**

```
bool IsHandlingEvents()
```

### SetIsAutoActivationEnabled

Toggles whether automatic activation is turned on.

**Syntax**

```
void SetIsAutoActivationEnabled (bool isEnabled)
```

### SetIsHandlingEvents

Toggles whether event handling is turned on.

**Syntax**

```
void SetIsHandlingEvents (bool isHandlingEvents)
```

### UiInteractableActionsBus

Handles action servicing for the `UiInteractableComponent`.

### GetHoverEndActionName

Gives back the name presently set for the hover end action.

**Syntax**

```
AZStd::string& GetHoverEndActionName()
```

### GetHoverStartActionName

Gives back the name presently set for the hover start action.

**Syntax**

```
AZStd::string& GetHoverStartActionName()
```

### GetPressedActionName

Gives back the name set for the pressed action.

**Syntax**

```
AZStd::string& GetPressedActionName()
```

### GetReleasedActionName

Gives back the name set for the released action.

**Syntax**

```
AZStd::string& GetReleasedActionName()
```

### SetHoverEndActionName

Assigns the name of the hover end action.

**Syntax**

```
SetHoverEndActionName(const AZStd::string& actionName)
```

### SetHoverStartActionName

Assigns the name of the hover start action.

**Syntax**

```
SetHoverStartActionName(const AZStd::string& actionName)
```

### SetPressedActionName

Assigns the name of the pressed action.

**Syntax**

```
SetPressedActionName(const AZStd::string& actionName)
```

### SetReleasedActionName

Assigns the name of the released action.

**Syntax**

```
SetReleasedActionName(const AZStd::string& actionName)
```

### UiInteractableStatesBus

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

### HasStateColor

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

### UiInteractableNotificationBus

Handles notification servicing for the `UIInteractableComponent`.

### OnHoverEnd

Invoked when a hover ends.

**Syntax**

```
void OnHoverEnd()
```

### OnHoverStart

Invoked when a hover begins.

**Syntax**

```
void OnHoverStart()
```

### OnPressed

Invoked once an element has been pressed.

**Syntax**

```
void OnPressed()
```

### OnReleased

Invoked once an element has been released.

**Syntax**

```
void OnReleased()
```

### OnReceivedHoverByNavigatingFromDescendant

Invoked once the element gains the hover through navigation arriving from a descendant.

**Syntax**

```
void OnReceivedHoverByNavigatingFromDescendant(AZ::EntityId descendantEntityId)
```

### UiNavigationBus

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

### SetOnDownEntity

Assigns which entity gains focus on a down press.

**Syntax**

```
void SetOnDownEntity(AZ::EntityId entityId)
```

### SetOnLeftEntity

Assigns which entity gains focus on a left press.

**Syntax**

```
void SetOnLeftEntity(AZ::EntityId entityId)
```

### SetOnRightEntity

Assigns which entity gains focus on a right press.

**Syntax**

```
void SetOnRightEntity(AZ::EntityId entityId)
```

### SetOnUpEntity

Assigns which entity gains focus on an up press.

**Syntax**

```
void SetOnUpEntity(AZ::EntityId entityId)
```

## UiLayout

### UiLayout

Supplies shared behavior across row, column, and grid layouts.

### UiLayoutBus

Handles message servicing for the `UILayout` components.

### GetHorizontalChildAlignment

Gives back how children are aligned horizontally.

**Syntax**

```
eUiHAlign GetHorizontalChildAlignment()
```

These are the choices for `eUiHAlign`.

```
enum eUiHAlign
    {
        eUiHAlign_Left,
        eUiHAlign_Center,
        eUiHAlign_Right
    };
```

### GetIgnoreDefaultLayoutCells

Gives back whether the default layout cell values that other components compute on the child get ignored.

**Syntax**

```
bool GetIgnoreDefaultLayoutCells()
```

### GetVerticalChildAlignment

Gives back how children are aligned vertically.

**Syntax**

```
eUiVAlign GetVerticalChildAlignment()
```

These are the choices for `eUiVAlign`.

```
enum eUiVAlign
    {
        eUiVAlign_Top,
        eUiVAlign_Center,
        eUiVAlign_Bottom
    };
```

### SetHorizontalChildAlignment

Assigns how children are aligned horizontally.

**Syntax**

```
void SetHorizontalChildAlignment(eUiHAlign hAlign)
```

For the `eUiHAlign` choices, refer to [GetHorizontalChildAlignment](#lua-scripting-ces-api-ui-uilayout-gethorizontalchildalignment).

### SetIgnoreDefaultLayoutCells

Assigns whether the default layout cell values that other components compute on the child get ignored.

**Syntax**

```
void SetIgnoreDefaultLayoutCells (bool ignore)
```

### SetVerticalChildAlignment

Assigns how children are aligned vertically.

**Syntax**

```
void SetVerticalChildAlignment(eUiVAlign vAlign)
```

For the `eUiVAlign` choices, refer to [GetVerticalChildAlignment](#lua-scripting-ces-api-ui-uilayout-getverticalchildalignment).

## UILayoutFitterComponent

### UILayoutFitterComponent

Use this component to set up a UI Layout Fitter in Amazon Lumberyard.

### UiLayoutFitterBus

Handles message servicing for the `UiLayoutFitterComponent`.

### GetHorizontalFit

Gives back whether the element resizes along the horizontal.

**Syntax**

```
bool GetHorizontalFit()
```

### SetHorizontalFit

Assigns whether the element resizes along the horizontal.

**Syntax**

```
void SetHorizontalFit(bool horizontalFit)
```

### GetVerticalFit

Gives back whether the element resizes along the vertical.

**Syntax**

```
bool GetVerticalFit()
```

### SetVerticalFit

Assigns whether the element resizes along the vertical.

**Syntax**

```
void SetVerticalFit(bool verticalFit)
```

## UIMaskComponent

### UIMaskComponent

Attaching a mask component to an element lets only a portion of its child elements' content (an image or text, for instance) show through.

### UiMaskBus

Handles message servicing for the `UiMaskComponent`.

### GetDrawBehind

Gives back whether the mask renders behind the child elements.

**Syntax**

```
bool GetDrawBehind()
```

### GetDrawInFront

Gives back whether the mask renders ahead of the child elements.

**Syntax**

```
bool GetDrawInFront()
```

### GetIsMaskingEnabled

Gives back whether masking is turned on.

**Syntax**

```
bool GetIsMaskingEnabled()
```

### GetUseAlphaTest

Gives back whether the alpha channel of the mask visual's texture defines the mask.

**Syntax**

```
bool GetUseAlphaTest()
```

### SetDrawBehind

Assigns whether the mask renders behind the child elements.

**Syntax**

```
void SetDrawBehind(bool drawMaskVisualBehindChildren)
```

### SetDrawInFront

Assigns whether the mask renders ahead of the child elements.

**Syntax**

```
void SetDrawInFront(bool drawMaskVisualInFrontOfChildren)
```

### SetIsMaskingEnabled

Assigns whether masking is turned on.

**Syntax**

```
void SetIsMaskingEnabled(bool enableMasking)
```

### SetUseAlphaTest

Assigns whether the alpha channel of the mask visual's texture defines the mask.

**Syntax**

```
void SetUseAlphaTest(bool useAlphaTest)
```

## UIScrollBarComponent

### UIScrollBarComponent

Manages the traits of a scroll bar.

### UiScrollBarBus

Handles message servicing for the `UiScrollBarComponent`.

### GetAutoFadeDelay

Gives back the fade delay, in seconds.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
float GetAutoFadeDelay()
```

### GetAutoFadeSpeed

Gives back the fade speed, in seconds.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
float GetAutoFadeSpeed()
```

### GetHandleEntity

Gives back the handle entity.

**Syntax**

```
AZ::EntityId GetHandleEntity()
```

### GetHandleSize

Gives back the handle's size relative to the scroll bar (0 - 1).

**Syntax**

```
float GetHandleSize()
```

### GetMinHandlePixelSize

Gives back the smallest handle size, in pixels.

**Syntax**

```
float GetMinHandlePixelSize()
```

### IsAutoFadeEnabled

Gives back whether auto fade is turned on.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
bool IsAutoFadeEnabled()
```

### SetAutoFadeDelay

Assigns the fade delay, in seconds.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
void SetAutoFadeDelay(float delay)
```

### SetAutoFadeEnabled

Assigns whether auto fade is turned on.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
void SetAutoFadeEnabled(bool isEnabled)
```

### SetAutoFadeSpeed

Assigns the fade speed, in seconds.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
void SetAutoFadeSpeed(float speed)
```

### SetHandleEntity

Assigns the handle entity.

**Syntax**

```
void SetHandleEntity(AZ::EntityId entityId)
```

### SetHandleSize

Assigns the handle's size relative to the scroll bar (0 - 1).

**Syntax**

```
void SetHandleSize(float size)
```

### SetMinHandlePixelSize

Assigns the smallest handle size, in pixels.

**Syntax**

```
void SetMinHandlePixelSize(float size)
```

### UiScrollerBus

Handles scrolling servicing for the `UiScrollBarComponent`.

### GetOrientation

Gives back the scroller's orientation.

**Syntax**

```
eUiScrollerOrientation GetOrientation()
```

These are the choices for `eUiScrollerOrientation`.

```
enum eUiScrollerOrientation
    {
        eUiScrollerOrientation_Horizontal,
        eUiScrollerOrientation_Vertical
    };
```

### GetValue

Gives back the scroller's current value (0 - 1).

**Syntax**

```
float GetValue()
```

### GetValueChangedActionName

Gives back the name of the action fired once the value has changed.

**Syntax**

```
const AZStd::string& GetValueChangedActionName()
```

### GetValueChangingActionName

Gives back the name of the action fired while the value is in the middle of changing.

**Syntax**

```
AZStd::string& GetValueChangingActionName()
```

### SetOrientation

Assigns the scroller's orientation.

**Syntax**

```
SetOrientation(eUiScrollerOrientation orientation)
```

For the `eUiScrollerOrientation` choices, refer to [GetOrientation](#lua-scripting-ces-api-ui-uiscrollbarcomponent-uiscrollerbus-getorientation).

### SetValue

Assigns the scroller's value (0 - 1).

**Syntax**

```
void SetValue(float value)
```

### SetValueChangedActionName

Assigns the action fired once the value has changed.

**Syntax**

```
void SetValueChangedActionName(const AZStd::string& actionName)
```

### SetValueChangingActionName

Assigns the name of the action fired while the value is in the middle of changing.

**Syntax**

```
void SetValueChangingActionName(const AZStd::string& actionName)
```
