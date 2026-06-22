# Uilayoutgridcomponent, Uilayoutrowcomponent, Uiradiobuttoncomponent, Uiscrollboxcomponent

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: UILayoutGridComponent; UILayoutRowComponent; UiRadioButtonComponent; UIScrollBoxComponent.

## UILayoutGridComponent

### UILayoutGridComponent

Manages the traits of a grid layout.

### UiLayoutGridBus

Handles message servicing for the `UiLayoutGridComponent`.

### GetCellSize

Gives back, measured in pixels, how large a child element is.

**Syntax**

```
AZ::Vector2 GetCellSize()
```

### GetHorizontalOrder

Gives back the layout's horizontal order.

**Syntax**

```
eUiHorizontalOrder GetHorizontalOrder()
```

These are the choices for `eUiHorizontalOrder`.

```
enum eUiHorizontalOrder
    {
        eUiHorizontalOrder_LeftToRight,
        eUiHorizontalOrder_RightToLeft
    };
```

### GetPadding

Gives back, measured in pixels, the padding kept inside the element's edges.

**Syntax**

```
UiPadding GetPadding()
```

These are the attributes of `UiPadding`.

```
class UiPadding
{
    int left;
    int right;
    int top;
    int bottom;
};
```

### GetSpacing

Gives back, measured in pixels, the gap between child elements.

**Syntax**

```
AZ::Vector2 GetSpacing()
```

### GetStartingDirection

Gives back the layout's starting direction.

**Syntax**

```
eUiLayoutGridStartingDirection GetStartingDirection()
```

These are the choices for `eUiLayoutGridStartingDirection`.

```
enum eUiLayoutGridStartingDirection
    {
        eUiLayoutGridStartingDirection_HorizontalOrder,
        eUiLayoutGridStartingDirection_VerticalOrder
    };
```

### GetVerticalOrder

Gives back the layout's vertical order.

**Syntax**

```
eUiVerticalOrder GetVerticalOrder()
```

These are the choices for `eUiVerticalOrder`.

```
enum eUiVerticalOrder
    {
        eUiVerticalOrder_TopToBottom,
        eUiVerticalOrder_BottomToTop
    };
```

### SetCellSize

Assigns a child element's size to the pixel count given.

**Syntax**

```
void SetCellSize(AZ::Vector2 size)
```

### SetHorizontalOrder

Assigns the layout's horizontal order.

**Syntax**

```
void SetHorizontalOrder(eUiHorizontalOrder order)
```

For the `eUiHorizontalOrder` choices, refer to [GetHorizontalOrder](#lua-scripting-ces-api-ui-uilayoutgridcomponent-uilayoutgridbus-gethorizontalorder).

### SetPadding

Assigns the padding inside the element's edges to the pixel count given.

**Syntax**

```
void SetPadding(UiPadding padding)
```

For the `UiPadding` choices, refer to [GetPadding](#lua-scripting-ces-api-ui-uilayoutgridcomponent-uilayoutgridbus-getpadding).

### SetSpacing

Assigns the gap between child elements to the pixel count given.

**Syntax**

```
void SetSpacing(AZ::Vector2 spacing)
```

### SetStartingDirection

Assigns the layout's starting direction.

**Syntax**

```
void SetStartingDirection(eUiLayoutGridStartingDirection direction)
```

For the `eUiLayoutGridStartingDirection` choices, refer to [GetStartingDirection](#lua-scripting-ces-api-ui-uilayoutgridcomponent-uilayoutgridbus-getstartingdirection).

### SetVerticalOrder

Assigns the layout's vertical order.

**Syntax**

```
void SetVerticalOrder(eUiVerticalOrder order)
```

For the `eUiVerticalOrder` choices, refer to [GetVerticalOrder](#lua-scripting-ces-api-ui-uilayoutgridcomponent-uilayoutgridbus-getverticalorder).

## UILayoutRowComponent

### UILayoutRowComponent

Manages how rows are laid out in the grid.

### UiLayoutRowBus

Messages that the `UiLayoutRowComponent` services.

### GetOrder

Gives back this layout's horizontal order.

**Syntax**

```
eUiHorizontalOrder GetOrder()
```

These are the choices for `eUiHorizontalOrder`.

```
enum eUiHorizontalOrder
    {
        eUiHorizontalOrder_LeftToRight,
        eUiHorizontalOrder_RightToLeft
    };
```

### GetPadding

Gives back, measured in pixels, the padding kept inside the element's edges.

**Syntax**

```
UiPadding GetPadding()
```

These are the choices for `UiPadding`.

```
class UiPadding
{
    int left;
    int right;
    int top;
    int bottom;
};
```

### GetSpacing

Gives back, measured in pixels, the gap between child elements.

**Syntax**

```
float GetSpacing()
```

### SetOrder

Assigns this layout's horizontal order.

**Syntax**

```
void SetOrder(eUiHorizontalOrder order)
```

For the `eUiHorizontalOrder` choices, refer to [GetOrder](#lua-scripting-ces-api-ui-uilayoutrowcomponent-uilayoutrowbus-getorder).

### SetPadding

Assigns the padding inside the element's edges to the pixel count given.

**Syntax**

```
void SetPadding(UiPadding padding)
```

For the `UiPadding` choices, refer to [GetPadding](#lua-scripting-ces-api-ui-uilayoutrowcomponent-uilayoutrowbus-getpadding).

### SetSpacing

Assigns the gap between child elements to the pixel count given.

**Syntax**

```
void SetSpacing(float spacing)
```

## UiRadioButtonComponent

### UiRadioButtonComponent

`UiRadioButtonComponent` lets you build a UI radio button in Amazon Lumberyard.

### UiRadioButtonBus

Handles message servicing for the `UiRadioButtonComponent`.

### GetState

Gives back the radio button's state: true when selected, false otherwise.

**Syntax**

```
bool GetState()
```

### GetGroup

Gives back the group the radio button belongs to.

**Syntax**

```
AZ::EntityId GetGroup()
```

### GetCheckedEntity

Gives back the child element shown while the radio button is selected.

**Syntax**

```
AZ::EntityId GetCheckedEntity()
```

### SetCheckedEntity

Assigns the child element to show while the radio button is selected.

**Syntax**

```
void SetCheckedEntity(AZ::EntityId entityId)
```

### GetUncheckedEntity

Gives back the child element shown while the radio button is cleared.

**Syntax**

```
AZ::EntityId GetUncheckedEntity()
```

### SetUncheckedEntity

Assigns the child element to show while the radio button is cleared.

**Syntax**

```
void SetUncheckedEntity(AZ::EntityId entityId)
```

### GetTurnOnActionName

Gives back the name of the action fired once the radio button is selected.

**Syntax**

```
const AZStd::string& GetTurnOnActionName()
```

### SetTurnOnActionName

Assigns the action fired once the radio button is selected.

**Syntax**

```
void SetTurnOnActionName(const AZStd::string & actionName)
```

### GetTurnOffActionName

Gives back the action fired once the radio button is cleared.

**Syntax**

```
const AZStd::string & GetTurnOffActionName()
```

### SetTurnOffActionName

Assigns the action fired once the radio button is cleared.

**Syntax**

```
void SetTurnOffActionName(const AZStd::string & actionName)
```

### GetChangedActionName

Gives back the action fired whenever the radio button's value changes.

**Syntax**

```
AZStd::string & GetChangedActionName()
```

### SetChangedActionName

Assigns the action fired whenever the radio button's value changes.

**Syntax**

```
void SetChangedActionName(const AZStd::string& actionName)
```

### UiRadioButtonCommunicationBus

Enables messaging between a radio button group and a radio button.

### SetState

Assigns the radio button's state: true when selected, false otherwise.

**Syntax**

```
void SetState(bool checked)
```

### SetGroup

Assigns the group the radio button belongs to.

**Syntax**

```
void SetGroup(AZ:EntityId group)
```

### UiRadioButtonNotificationBus

Handles notification servicing for the `UiRadioButtonComponent`.

### OnRadioButtonStateChange

Signals that the radio button's state has changed.

**Syntax**

```
void OnRadioButtonStateChange(bool checked)
```

## UIScrollBoxComponent

### UIScrollBoxComponent

Manages the traits of a scroll box.

### UiScrollBoxBus

Handles message servicing for the `UiScrollBoxComponent`.

### FindClosestContentChildElement

Locates which child of the content element sits nearest the content anchors at the present scroll offset (that is, the child currently selected).

**Syntax**

```
AZ::EntityId FindClosestContentChildElement()
```

### GetContentEntity

Gives back the scroll box's content element.

**Syntax**

```
AZ::EntityId GetContentEntity()
```

### GetHorizontalScrollBarEntity

Gives back the scroll box's horizontal scroll bar element.

**Syntax**

```
AZ::EntityId GetHorizontalScrollBarEntity()
```

### GetHorizontalScrollBarVisibility

Gives back the visibility behavior set for the scroll box's horizontal scroll bar.

**Syntax**

```
eUiScrollBoxScrollBarVisibility GetHorizontalScrollBarVisibility()
```

These are the choices for `eUiScrollBoxScrollBarVisibility`.

```
enum eUiScrollBoxScrollBarVisibility
    {
        eUiScrollBoxScrollBarVisibility_AlwaysShow,
        eUiScrollBoxScrollBarVisibility_AutoHide,
        eUiScrollBoxScrollBarVisibility_AutoHideAndResizeViewport
    };
```

### GetIsHorizontalScrollingEnabled

Gives back whether the scroll box permits horizontal scrolling.

**Syntax**

```
bool GetIsHorizontalScrollingEnabled()
```

### GetIsScrollingConstrained

Gives back whether the scroll box keeps scrolling confined to the content area.

**Syntax**

```
bool GetIsScrollingConstrained()
```

### GetIsVerticalScrollingEnabled

Gives back whether the scroll box permits vertical scrolling.

**Syntax**

```
bool GetIsVerticalScrollingEnabled()
```

### GetNormalizedScrollValue

Gives back the scroll value across the range 0 – 1.

**Syntax**

```
AZ::Vector2 GetNormalizedScrollValue()
```

### GetScrollOffset

Gives back the scroll box's scroll offset, which is the distance from the content element's anchor point to its pivot.

**Syntax**

```
AZ::Vector2 GetScrollOffset()
```

### GetScrollOffsetChangedActionName

Gives back the action fired once a scroll box drag finishes.

**Syntax**

```
const AZStd::string& GetScrollOffsetChangedActionName()
```

### GetScrollOffsetChangingActionName

Gives back the action fired throughout a scroll box drag.

**Syntax**

```
AZStd::string& GetScrollOffsetChangingActionName()
```

### GetSnapGrid

Gives back the scroll box's snapping grid.

**Syntax**

```
AZ::Vector2 GetSnapGrid()
```

### GetSnapMode

Gives back the scroll box's snap mode.

**Syntax**

```
eUiScrollBoxSnapMode GetSnapMode()
```

These are the choices for `eUiScrollBoxSnapMode`.

```
enum eUiScrollBoxSnapMode
    {
        eUiScrollBoxSnapMode_None,
        eUiScrollBoxSnapMode_Children,
        eUiScrollBoxSnapMode_Grid
    };
```

### GetVerticalScrollBarEntity

Gives back the scroll box's vertical scroll bar element.

**Syntax**

```
AZ::EntityId GetVerticalScrollBarEntity()
```

### GetVerticalScrollBarVisibility

Gives back the visibility behavior set for the scroll box's vertical scroll bar.

**Syntax**

```
eUiScrollBoxScrollBarVisibility GetVerticalScrollBarVisibility()
```

### HasHorizontalContentToScroll

Gives back whether any content exists to scroll horizontally.

**Syntax**

```
bool HasHorizontalContentToScroll()
```

### HasVerticalContentToScroll

Gives back whether any content exists to scroll vertically.

**Syntax**

```
bool HasVerticalContentToScroll()
```

### SetContentEntity

Assigns the scroll box's content element.

**Syntax**

```
void SetContentEntity(AZ::EntityId entityId)
```

### SetHorizontalScrollBarEntity

Assigns the scroll box's horizontal scroll bar element.

**Syntax**

```
void SetHorizontalScrollBarEntity(AZ::EntityId entityId)
```

### SetHorizontalScrollBarVisibility

Assigns the visibility behavior for the scroll box's horizontal scroll bar.

**Syntax**

```
void SetHorizontalScrollBarVisibility(eUiScrollBoxScrollBarVisibility visibility)
```

For the `eUiScrollBoxScrollBarVisibility` choices, refer to [GetHorizontalScrollBarVisibility](#lua-scripting-ces-api-ui-uiscrollboxcomponent-uiscrollboxbus-gethorizontalscrollbarvisibility).

### SetIsHorizontalScrollingEnabled

Assigns whether the scroll box permits horizontal scrolling.

**Syntax**

```
void SetIsHorizontalScrollingEnabled(bool isEnabled)
```

### SetIsScrollingConstrained

Assigns whether the scroll box keeps scrolling confined to the content area.

**Syntax**

```
void SetIsScrollingConstrained(bool isConstrained)
```

### SetIsVerticalScrollingEnabled

Assigns whether the scroll box permits vertical scrolling.

**Syntax**

```
void SetIsVerticalScrollingEnabled(bool isEnabled)
```

### SetScrollOffset

Assigns the scroll box's scroll offset.

**Syntax**

```
void SetScrollOffset(AZ::Vector2 scrollOffset)
```

### SetScrollOffsetChangedActionName

Assigns the action fired once a scroll box drag finishes.

**Syntax**

```
void SetScrollOffsetChangedActionName(const AZStd::string& actionName)
```

### SetScrollOffsetChangingActionName

Assigns the action fired throughout a scroll box drag.

**Syntax**

```
void SetScrollOffsetChangingActionName(const AZStd::string& actionName)
```

### SetSnapGrid

Assigns the scroll box's snapping grid.

**Syntax**

```
void SetSnapGrid(AZ::Vector2 snapGrid)
```

### SetSnapMode

Assigns the scroll box's snap mode.

**Syntax**

```
void SetSnapMode(eUiScrollBoxSnapMode snapMode)
```

For the `eUiScrollBoxSnapMode` choices, refer to [GetSnapMode](#lua-scripting-ces-api-ui-uiscrollboxcomponent-uiscrollboxbus-getsnapmode).

### SetVerticalScrollBarEntity

Assigns the scroll box's vertical scroll bar element.

**Syntax**

```
void SetVerticalScrollBarEntity(AZ::EntityId entityId)
```

### SetVerticalScrollBarVisibility

Assigns the visibility behavior for the scroll box's vertical scroll bar.

**Syntax**

```
void SetVerticalScrollBarVisibility(eUiScrollBoxScrollBarVisibility visibility
```

### UiScrollBoxNotificationBus

Carries notifications about scroll offset changes on the `UiScrollBoxComponent`.

### OnScrollOffsetChanged

Invoked once the scroll offset has changed.

**Syntax**

```
void OnScrollOffsetChanged(AZ::Vector2 newScrollOffset)
```

### OnScrollOffsetChanging

Invoked while the scroll offset is changing.

**Syntax**

```
void OnScrollOffsetChanging(AZ::Vector2 newScrollOffset)
```

### UiScrollableNotificationBus

Carries notifications about scrollable value changes on the `UiScrollBoxComponent`.

### OnScrollableValueChanged

Invoked once the scroll value (0 - 1) has changed.

**Syntax**

```
void OnScrollableValueChanged(AZ::Vector2 value)
```

### OnScrollableValueChanging

Invoked while the scroll value (0 - 1) is changing.

**Syntax**

```
void OnScrollableValueChanging(AZ::Vector2 value)
```
