# Uislidercomponent, Uitextinputcomponent, Uitooltipcomponent, Uitooltipdisplaycomponent ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: UISliderComponent; UITextInputComponent; UITooltipComponent; UITooltipDisplayComponent; UI World Components; Basic Structure of a Component Entity Lua Script; The Lua Environment \(Advanced\).

## UISliderComponent

### UISliderComponent

Manages a slider's values.

### UiSliderBus

Handles message servicing for the `UiSliderComponent`.

### GetFillEntity

Gives back the fill element.

**Syntax**

```
AZ::EntityId GetFillEntity()
```

### GetManipulatorEntity

Gives back the entity ID of the manipulator element.

**Syntax**

```
AZ::EntityId GetManipulatorEntity()
```

### GetMaxValue

Gives back the slider's maximum value.

**Syntax**

```
float GetMaxValue()
```

### GetMinValue

Gives back the slider's minimum value.

**Syntax**

```
float GetMinValue()
```

### GetStepValue

Gives back the smallest step permitted between values. A value of zero lifts the restriction.

**Syntax**

```
float GetStepValue()
```

### GetTrackEntity

Gives back the track element.

**Syntax**

```
AZ::EntityId GetTrackEntity()
```

### GetValue

Gives back the slider's value.

**Syntax**

```
float GetValue()
```

### GetValueChangedActionName

Gives back the action fired once the value finishes changing.

**Syntax**

```
const AZStd::string& GetValueChangedActionName()
```

### GetValueChangingActionName

Gives back the name of the action fired while the value is in the middle of changing.

**Syntax**

```
const AZStd::string& GetValueChangingActionName()
```

### SetFillEntity

Assigns the fill element.

**Syntax**

```
void SetFillEntity(AZ::EntityId entityId)
```

### SetManipulatorEntity

Assigns the manipulator element.

**Syntax**

```
void SetManipulatorEntity(AZ::EntityId entityId)
```

### SetMaxValue

Assigns the slider's maximum value.

**Syntax**

```
void SetMaxValue(float value)
```

### SetMinValue

Assigns the slider's minimum value.

**Syntax**

```
void SetMinValue(float value)
```

### SetStepValue

Assigns the smallest step permitted between values. Pass zero to lift the restriction.

**Syntax**

```
void SetStepValue(float step)
```

### SetTrackEntity

Assigns the track element.

**Syntax**

```
void SetTrackEntity(AZ::EntityId entityId)
```

### SetValue

Assigns the slider's value.

**Syntax**

```
void SetValue(float value)
```

### SetValueChangedActionName

Assigns the action fired once the value is done changing.

**Syntax**

```
void SetValueChangedActionName(const AZStd::string& actionName)
```

### SetValueChangingActionName

Assigns the action fired while the value is in the middle of changing.

**Syntax**

```
void SetValueChangingActionName(const AZStd::string& actionName)
```

### UiSliderNotificationBus

Handles notification servicing for the `UiSliderComponent`.

### OnSliderValueChanged

The slider value is done changing.

**Syntax**

```
void OnSliderValueChanged(float value)
```

### OnSliderValueChanging

The slider value is in the middle of changing.

**Syntax**

```
void OnSliderValueChanging(float value)
```

## UITextInputComponent

### UITextInputComponent

A text input component gives players a way to enter text.

### UiTextInputBus

Handles message servicing for the `UiTextInputComponent`.

### GetChangeAction

Gives back the action fired once the text changes.

**Syntax**

```
const AZStd::string& GetChangeAction()
```

### GetCursorBlinkInterval

Gives back the text input's cursor blink interval.

**Syntax**

```
float GetCursorBlinkInterval()
```

### GetEndEditAction

Gives back the action fired once text editing wraps up.

**Syntax**

```
const AZStd::string& GetEndEditAction()
```

### GetEnterAction

Gives back the action fired once enter is pressed.

**Syntax**

```
const AZStd::string& GetEnterAction()
```

### GetIsPasswordField

Gives back whether the text input is set up as a password field.

**Syntax**

```
bool GetIsPasswordField()
```

### GetMaxStringLength

Gives back how many characters may be entered at most.

**Syntax**

```
int GetMaxStringLength()
```

### GetPlaceHolderTextEntity

Gives back the placeholder text element.

**Syntax**

```
AZ::EntityId GetPlaceHolderTextEntity()
```

### GetReplacementCharacter

Gives back the character used to mask password text.

**Syntax**

```
char GetReplacementCharacter()
```

### GetText

Gives back the text string the element is showing or editing.

**Syntax**

```
AZStd::string GetText()
```

### GetTextCursorColor

Gives back the color applied to the text cursor.

**Syntax**

```
AZ::Color GetTextCursorColor()
```

### GetTextEntity

Gives back the text element.

**Syntax**

```
AZ::EntityId GetTextEntity()
```

### GetTextSelectionColor

Gives back the color applied to the text background while it is selected.

**Syntax**

```
AZ::Color GetTextSelectionColor()
```

### SetChangeAction

Assigns the action fired once the text changes.

**Syntax**

```
void SetChangeAction(const AZStd::string& actionName)
```

### SetCursorBlinkInterval

Assigns the text input's cursor blink interval.

**Syntax**

```
void SetCursorBlinkInterval(float interval)
```

### SetEndEditAction

Assigns the action fired once text editing wraps up.

**Syntax**

```
void SetEndEditAction(const AZStd::string& actionName)
```

### SetEnterAction

Assigns the action fired once enter is pressed.

**Syntax**

```
void SetEnterAction(const AZStd::string& actionName)
```

### SetIsPasswordField

Assigns whether the text input is set up as a password field.

**Syntax**

```
void SetIsPasswordField(bool passwordField)
```

### SetMaxStringLength

Assigns how many characters may be entered at most.

**Syntax**

```
void SetMaxStringLength(int maxCharacters)
```

### SetPlaceHolderTextEntity

Assigns the placeholder text element.

**Syntax**

```
void SetPlaceHolderTextEntity(AZ::EntityId textEntity)
```

### SetReplacementCharacter

Assigns the character used to mask password text.

**Syntax**

```
void SetReplacementCharacter(char replacementChar)
```

### SetText

Assigns the text string the element shows or edits.

**Syntax**

```
void SetText(const AZStd::string& text)
```

### SetTextCursorColor

Assigns the color applied to the text cursor.

**Syntax**

```
void SetTextCursorColor(const AZ::Color& color)
```

### SetTextEntity

Assigns the text element.

**Syntax**

```
void SetTextEntity(AZ::EntityId textEntity)
```

### SetTextSelectionColor

Assigns the color applied to the text background while it is selected.

**Syntax**

```
void SetTextSelectionColor(const AZ::Color& color)
```

### UiTextInputNotificationBus

Handles notification servicing for the `UiTextInputComponent`.

### OnTextInputChange

Invoked whenever a character is added, removed, or altered.

**Syntax**

```
void OnTextInputChange(const AZStd::string& textString)
```

### OnTextInputEndEdit

Invoked once text editing finishes.

**Syntax**

```
void OnTextInputEndEdit(const AZStd::string& textString)
```

### OnTextInputEnter

Invoked once **Enter** is pressed on the keyboard.

**Syntax**

```
void OnTextInputEnter(const AZStd::string& textString)
```

## UITooltipComponent

### UITooltipComponent

A tooltip component supplies the text shown by a tooltip.

### UiTooltipBus

Handles message servicing for the `UiTooltipComponent`.

### GetText

Gives back the tooltip text.

**Syntax**

```
AZStd::string GetText()
```

### SetText

Assigns the tooltip text.

**Syntax**

```
void SetText(const AZStd::string& text)
```

## UITooltipDisplayComponent

### UITooltipDisplayComponent

Manages how a tooltip is displayed.

### UiTooltipDisplayBus

Handles message servicing for the `UiTooltipDisplayComponent`.

### GetAutoPosition

Gives back whether the tooltip display element positions itself automatically.

**Syntax**

```
bool GetAutoPosition()
```

### GetAutoPositionMode

Gives back the auto position mode.

**Syntax**

```
AutoPositionMode GetAutoPositionMode()
```

These are the choices for `AutoPositionMode`.

```
enum AutoPositionMode
    {
        OffsetFromMouse,
        OffsetFromElement
    };
```

### GetAutoSize

Gives back whether the tooltip display element resizes so the text element matches the size of the string.

**Syntax**

```
bool GetAutoSize()
```

### GetDelayTime

Gives back how long to hold off before showing the tooltip display element once the trigger condition fires.

**Syntax**

```
float GetDelayTime()
```

### GetDisplayTime

Gives back how long the tooltip display element stays visible.

**Syntax**

```
float GetDisplayTime()
```

### GetOffset

Gives back the offset from the tooltip display element's pivot to the mouse position.

**Syntax**

```
const AZ::Vector2& GetOffset()
```

### GetTextEntity

Gives back the entity ID of the text element used for resizing.

**Syntax**

```
AZ::EntityId GetTextEntity()
```

### GetTriggerMode

Gives back the trigger mode, which spells out the condition that brings up the tooltip.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
TriggerMode GetTriggerMode()
```

These are the choices for `TriggerMode`.

```
enum TriggerMode
    {
        OnHover,
        OnPress,
        OnClick
    };
```

### SetAutoPosition

Assigns whether the tooltip display element positions itself automatically.

**Syntax**

```
void SetAutoPosition(bool autoPosition)
```

### SetAutoPositionMode

Assigns the auto position mode.

**Syntax**

```
void SetAutoPositionMode(AutoPositionMode autoPositionMode)
```

These are the choices for `AutoPositionMode`.

```
enum AutoPositionMode
    {
        OffsetFromMouse,
        OffsetFromElement
    };
```

### SetAutoSize

Assigns whether the tooltip display element resizes so the text element matches the size of the string.

**Syntax**

```
void SetAutoSize(bool autoSize)
```

### SetDelayTime

Assigns how long to hold off before showing the tooltip display element once the trigger condition fires.

**Syntax**

```
void SetDelayTime(float delayTime)
```

### SetDisplayTime

Assigns how long the tooltip display element stays visible.

**Syntax**

```
void SetDisplayTime(float displayTime)
```

### SetOffset

Assigns the offset from the tooltip display element's pivot to the mouse position.

**Syntax**

```
void SetOffset(const AZ::Vector2& offset)
```

### SetTextEntity

Assigns the entity ID of the text element used for resizing. That text element has to be a child of this entity.

**Syntax**

```
void SetTextEntity(AZ::EntityId textEntity)
```

### SetTriggerMode

Assigns the trigger condition under which the tooltip appears after the configured delay time runs out.

**Minimum Lumberyard Version: **1.24

**Syntax**

```
void SetTriggerMode(TriggerMode triggerMode)
```

These are the choices for `TriggerMode`.

```
enum TriggerMode
    {
        OnHover,
        OnPress,
        OnClick
    };
```

## UI World Components

### UI World Components

Manages the loading and unloading of UI canvases.

### UiCanvasAssetRefBus

Handles message servicing for the `UiCanvasAssetRefComponent`.

### LoadCanvas

Loads the UI canvas from the stored asset reference and gives back the entity ID of the canvas that loaded.

**Syntax**

```
AZ::EntityId LoadCanvas()
```

### UnloadCanvas

Unloads the UI canvas tied to the stored asset reference.

**Syntax**

```
void UnloadCanvas()
```

### UiCanvasAssetRefNotificationBus

Deals with events raised by the `UiCanvasAssetRefComponent`.

### OnCanvasLoadedIntoEntity

Invoked once the canvas asset reference loads a UI canvas.

**Syntax**

```
void OnCanvasLoadedIntoEntity(AZ::EntityId uiCanvasEntity)
```

### UiCanvasProxyRefBus

Handles message servicing for the `UiCanvasProxyRefComponent`.

### SetCanvasRefEntity

Assigns which entity manages this proxy's UI canvas.

**Syntax**

```
void SetCanvasRefEntity(AZ::EntityId canvasAssetRefEntity)
```

### UiCanvasRefBus

Handles message servicing for both the `UiCanvasAssetRefComponent` and the `UiCanvasProxyRefComponent`.

### GetCanvas

Gives back the UI canvas linked to this entity

**Syntax**

```
AZ::EntityId GetCanvas()
```

### UiCanvasRefNotificationBus

Sends out notifications whenever the UI canvas reference changes.

### OnCanvasRefChanged

Invoked once the canvas a `UiCanvasAssetRefComponent` points to has changed. That can occur after a call to [LoadCanvas](#lua-scripting-ces-api-ui-world-components-uicanvasassetrefbus-loadcanvas), [UnloadCanvas](#lua-scripting-ces-api-ui-world-components-uicanvasassetrefbus-unloadcanvas), or [SetCanvasRefEntity](#lua-scripting-ces-api-ui-world-components-uicanvasproxyrefbus-setcanvasrefentity).

**Syntax**

```
void OnCanvasRefChanged(AZ::EntityId uiCanvasRefEntity, AZ::EntityId uiCanvasEntity
```

## Basic Structure of a Component Entity Lua Script

### Basic Structure of a Component Entity Lua Script

A script meant to act as a component holds a table (called the script table) that supplies the script's functionality. Lua handles this table the way it would a class. Typically a script table is built from these pieces:
+ An optional `Properties` table nested inside the script table. The `Properties` table gives you an interface for tailoring the script's behavior from within the editor.
+ An `OnActivate()` function the engine invokes when the entity carrying the script becomes active.
+ An `OnDeactivate()` function the engine invokes when the entity carrying the script becomes inactive.

A bare-bones script appears in the following example.

```
-- ScriptName.lua

local ScriptName =
{
    Properties =
    {
        -- Property definitions
    }
}

function ScriptName:OnActivate()
     -- Activation Code
end

function ScriptName:OnDeactivate()
     -- Deactivation Code
end

return ScriptName
```

For every Lua script component, Lumberyard builds a table known as the entity table. The script table inside the referenced script serves as the metatable for that entity table. As a result of this link, any time a method in the script runs, the self parameter (implicit in most cases) points at the entity table.

The entity table then has access to the following properties and methods:
+ A `Properties` table cloned from the script table's `Properties` table, with default values supplied wherever they apply.
+ An `entityId` property holding an `EntityId` object that points at the current entity.
+ An `IsMaster` function the script can call to find out whether the script presently running lives on the primary node or a proxy node. It is available only when the script component has networking enabled.

### Built-in Types and Methods

The Lumberyard engine ships a range of types and methods handy for building games. A great many of these types and methods show up in the class view found in Lumberyard's Lua IDE. To learn more about that class view, see [Lua Editor](lua-editor-debugger.md).

## The Lua Environment \(Advanced\)

### The Lua Environment (Advanced)

Out of the box, the Lumberyard component entity Lua setup runs as a single Lua environment (a `lua_State`). That environment is bound to the `BehaviorContext` owned by the `ComponentApplication`, which gives it reach into every API operation reflected at startup.

### Adding Other VMs

You can bring in more `ScriptContext` instances by way of the `ScriptSystemBus` (either call `AddContextWithId`, or build your own and call `AddContext`). To make a new context debuggable, register it through `ScriptDebugAgentBus::RegisterContext`.

### Reusing Code

Lua lets you pull in and run scripts from other Lua files through the built-in Lua [require] function. Keep in mind that this function expects a particular path format: the path is separated by periods rather than slashes, carries no `.lua` extension, and is given relative to the Lumberyard assets directory. If, for instance, you want `require` to pull shared functionality from the project's `Scripts` directory into your scripts, code along the lines of the example below works.

```
local library = require("Scripts.MyLibraryFile")
```
