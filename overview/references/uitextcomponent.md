# Uitextcomponent, Uitransform2Dcomponent, Debugging Lua Scripts, Alternate Web Services ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: UITextComponent; UITransform2dComponent; Debugging Lua Scripts; Alternate Web Services; Lumberyard Blog, Forums, and Feedback; Documentation Archive; Using Lumberyard Editor; Using Lumberyard Setup Assistant Batch.

## UITextComponent

### UITextComponent

Manages the text and its formatting on a text element.

### UiTextBus

Handles message servicing for the `UiTextComponent`.

### GetColor

Gives back the color the text string is drawn in.

**Syntax**

```
AZ::Color GetColor()
```

### GetFont

Gives back the font's pathname.

**Syntax**

```
AZStd::string GetFont()
```

### GetFontEffect

Gives back the font effect.

**Syntax**

```
int GetFontEffect()
```

### GetFontSize

Gives back the font size in points.

**Syntax**

```
float GetFontSize()
```

### GetHorizontalTextAlignment

Gives back how the text is aligned horizontally.

**Syntax**

```
eUiHAlign GetHorizontalTextAlignment()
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

### GetOverflowMode

Gives back how the text handles overflow.

**Syntax**

```
eUiTextOverflowMode GetOverflowMode()
```

These are the choices for `eUiTextOverflowMode`.

```
enum eUiTextOverflowMode
    {
        eUiTextOverflowMode_OverflowText,
        eUiTextOverflowMode_ClipText
    };
```

### GetText

Gives back the text string the element is showing.

**Syntax**

```
AZStd::string GetText()
```

### GetVerticalTextAlignment

Gives back how the text is aligned vertically.

**Syntax**

```
eUiVAlign GetVerticalTextAlignment()
```

These are the choices for eUiVAlign.

```
enum eUiVAlign
    {
        eUiVAlign_Top,
        eUiVAlign_Center,
        eUiVAlign_Bottom
    };
```

### GetWrapText

Gives back whether the text wraps.

**Syntax**

```
eUiTextWrapTextSetting GetWrapText()
```

These are the choices for `eUiTextWrapTextSetting`.

```
enum eUiTextWrapTextSetting
    {
        eUiTextWrapTextSetting_NoWrap,
        eUiTextWrapTextSetting_Wrap
    };
```

### SetColor

Assigns the color the text string is drawn in.

**Syntax**

```
void SetColor(const AZ::Color& color)
```

### SetFont

Assigns the font's pathname.

**Syntax**

```
void SetFont(const AZStd::string& fontPath)
```

### SetFontEffect

Assigns the font effect.

**Syntax**

```
void SetFontEffect(int effectIndex)
```

### SetFontSize

Assigns the font size in points.

**Syntax**

```
void SetFontSize(float size)
```

### SetHorizontalTextAlignment

Assigns how the text is aligned horizontally.

**Syntax**

```
void SetHorizontalTextAlignment(eUiHAlign alignment)
```

For the `eUiHAlign` choices, refer to [GetHorizontalTextAlignment](#lua-scripting-ces-api-ui-uitextcomponent-uitextbus-gethorizontaltextalignment).

### SetOverflowMode

Assigns how the text handles overflow.

**Syntax**

```
void SetOverflowMode(eUiTextOverflowMode overflowMode)
```

For the `eUiTextOverflowMode` choices, refer to [GetOverflowMode](#lua-scripting-ces-api-ui-uitextcomponent-uitextbus-getoverflowmode).

### SetText

Assigns the text string the element shows.

**Syntax**

```
void SetText(const AZStd::string& text)
```

### SetVerticalTextAlignment

Assigns how the text is aligned vertically.

**Syntax**

```
void SetVerticalTextAlignment(eUiVAlign alignment)
```

For the `eUiVAlign` choices, refer to [GetVerticalTextAlignment](#lua-scripting-ces-api-ui-uitextcomponent-uitextbus-getverticaltextalignment).

### SetWrapText

Assigns whether the text wraps.

**Syntax**

```
void SetWrapText(eUiTextWrapTextSetting wrapSetting)
```

For the `eUiTextWrapTextSetting` choices, refer to [GetWrapText](#lua-scripting-ces-api-ui-uitextcomponent-uitextbus-getwraptext).

## UITransform2dComponent

### UITransform2dComponent

Manages position, scale, rotation, anchor, and offset settings on UI elements.

### UiTransformBus

Handles message servicing for the `UiTransform2dComponent`.

### GetCanvasPosition

Gives back this element's position within canvas space.

**Syntax**

```
AZ::Vector2 GetCanvasPosition()
```

### GetLocalPosition

Gives back this element's position relative to the center of its anchors.

**Syntax**

```
AZ::Vector2 GetLocalPosition()
```

### GetPivot

Gives back the pivot point.

**Syntax**

```
AZ::Vector2 GetPivot()
```

### GetScale

Gives back the scale.

**Syntax**

```
AZ::Vector2 GetScale()
```

### GetScaleToDeviceMode

Gives back how this element together with all its child elements scales to make up for the gap between the authored canvas size and the real viewport size.

**Syntax**

```
ScaleToDeviceMode GetScaleToDeviceMode()
```

These are the choices for `ScaleToDeviceMode`.

```
enum ScaleToDeviceMode
    {
        None
        UniformScaleToFit,
        UniformScaleToFill,
        UniformScaleToFitX,
        UniformScaleToFitY,
        NonUniformScale,
        ScaleXOnly,
        ScaleYOnly
    };
```

### GetViewportPosition

Gives back this element's position within viewport space.

**Syntax**

```
AZ::Vector2 GetViewportPosition()
```

### GetZRotation

Gives back the rotation around the z-axis.

**Syntax**

```
float GetZRotation()
```

### MoveCanvasPositionBy

Shifts this element within canvas space.

**Syntax**

```
void MoveCanvasPositionBy(const AZ::Vector2& offset)
```

### MoveLocalPositionBy

Shifts this element relative to the center of its anchors.

**Syntax**

```
void MoveLocalPositionBy(const AZ::Vector2& offset)
```

### MoveViewportPositionBy

Shifts this element within viewport space.

**Syntax**

```
void MoveViewportPositionBy(const AZ::Vector2& offset)
```

### SetCanvasPosition

Assigns this element's position within canvas space.

**Syntax**

```
void SetCanvasPosition(const AZ::Vector2& position)
```

### SetLocalPosition

Assigns this element's position relative to the center of its anchors.

**Syntax**

```
void SetLocalPosition(const AZ::Vector2& position)
```

### SetPivot

Assigns the pivot point.

**Syntax**

```
void SetPivot(AZ::Vector2 pivot)
```

### SetScale

Assigns the scale.

**Syntax**

```
void SetScale(AZ::Vector2 scale)
```

### SetScaleToDeviceMode

Assigns how this element together with all its child elements scales to make up for the gap between the authored canvas size and the real viewport size.

**Syntax**

```
void SetScaleToDeviceMode(ScaleToDeviceMode scaleToDeviceMode)
```

These are the choices for `scaleToDeviceMode`.

```
enum ScaleToDeviceMode
    {
        None
        UniformScaleToFit,
        UniformScaleToFill,
        UniformScaleToFitX,
        UniformScaleToFitY,
        NonUniformScale,
        ScaleXOnly,
        ScaleYOnly
    };
```

### SetViewportPosition

Assigns this element's position within viewport space.

**Syntax**

```
void SetViewportPosition(const AZ::Vector2& position)
```

### SetZRotation

Assigns the rotation around the z-axis.

**Syntax**

```
void SetZRotation(float rotation)
```

### UiTransform2dBus

Handles anchor and offset servicing for the `UITransform2dComponent`.

### GetAnchors

Gives back the UI anchors.

**Syntax**

```
UiAnchors GetAnchors()
```

These are the choices for `UiAnchors`.

```
class UiAnchors
{
    float left;
    float top;
    float right;
    float bottom;
};
```

### GetOffsets

Gives back the UI offsets.

**Syntax**

```
UiOffsets GetOffsets()
```

These are the choices for `UiOffsets`.

```
class UiOffsets
{
    float left;
    float top;
    float right;
    float bottom;
};
```

### SetAnchors

Assigns the anchors.

**Syntax**

```
void SetAnchors(UiAnchors anchors, bool adjustOffsets, bool allowPush)
```

For the `UiAnchors` choices, refer to [GetAnchors](#lua-scripting-ces-api-ui-uitransform2dcomponent-uitransform2dbus-getanchors).

****

| **Parameter** | **Description** |
| --- | --- |
| adjustOffsets | When true, the offsets shift so the rectangle keeps the same position. |
| allowPush | Comes into play only when the anchors are invalid. When true, changing an anchor so it overlaps the opposite anchor pushes that opposite anchor along. |

### SetOffsets

Assigns UI offsets.

**Syntax**

```
void SetOffsets(UiOffsets offsets)
```

For the `UiOffsets` choices, refer to [GetOffsets](#lua-scripting-ces-api-ui-uitransform2dcomponent-uitransform2dbus-getoffsets).

### SetPivotAndAdjustOffsets

Assigns the pivot and shifts the offsets so this element holds its place.

**Syntax**

```
void SetPivotAndAdjustOffsets(AZ::Vector2 pivot)
```

## Debugging Lua Scripts

### Debugging Lua Scripts

Lumberyard hands Lua scripts a handful of functions that smooth out debugging.

### Logging to the Console

Send text to Lumberyard Editor and the game console by calling the `Debug.Log()` function.

The `Debug.Log()` function is put to use in the following example.

```
local LoggingTest = { }
function LoggingTest:OnActivate()
    componentName = "MyComponent"
    Debug.Log(componentName .. " has been activated.")
end

return LoggingTest
```

### Using an Assert to Detect Potential Issues

Call the `assert` function to surface an error message in the console when you spot conditions that could lead to a fault during execution. It accepts two arguments: a condition that resolves to true or false, plus a message to print should that condition be false.

The `assert` function is put to use in the following example.

```
function SampleScript:DoStuff()
    -- This value should never be negative
    assert( self.positiveValue >= 0, "Expected a positive value! Got: " .. self.positiveValue )
end

-- Console output when the value of self.positiveValue is -5:
-- [Error] Lua error (2 - [string "q:/lyengine/branches/systems/dev/samplespro..."]:61: Expected a positive value! Got: -5) during call samplescript:DoStuff
```

### Communicating Errors

Call the `Debug.Error()` function to print an error in the console and stop the current script function from running further. This does not stop the whole script from running. Should you have active handlers in place, the engine can still call them as it posts notifications. Argument-wise, `Debug.Error()` mirrors `Debug.Assert`, accepting a condition together with a message. The message shows up in bright red, and execution stops only when the condition is false.

The `Debug.Error()` function is put to use in the following example.

```
function SampleScript:CheckAndError()
    -- This value should never be negative
    Debug.Error( self.positiveValue >= 0, "Detected a negative value: " .. self.positiveValue )
end

-- Console output when the value of self.positiveValue is -5:
-- [Error] Error on argument 0: Detected a negative value: -5
```

### Displaying a Warning When User Attention Is Required

A script condition can arise that does no harm to how the script runs yet might be worth letting the user know about. The `Debug.Warning()` function takes arguments much like the `Error` and `Assert` functions, but it simply prints an orange warning message in the console. Execution carries on uninterrupted.

The `Debug.Warning()` function is put to use in the following example.

```
function SampleScript:CheckValue()
    -- This value should probably never be negative
    Debug.Warning( self.positiveValue >= 0, "Detected a negative value: " .. self.positiveValue )
end

-- Console output when the value of self.positiveValue is -5:
-- [Warning] Warning on argument 0: Detected a negative value: -5
```

## Alternate Web Services

### Alternate Web Services

Within the [Lumberyard Service Terms], an "Alternate Web Service" refers to any non-AWS compute, database, storage, or container offering that resembles or could stand in for these services: Amazon EC2, Amazon Lambda, Amazon DynamoDB, Amazon RDS, Amazon S3, Amazon EBS, Amazon EC2 Container Service, or Amazon GameLift.

## Lumberyard Blog, Forums, and Feedback

### Lumberyard Blog, Forums, and Feedback

While we go on refining Lumberyard, we'd like to thank our entire game developer community. Your presence in the forums, your messages, and your bug reports are a big part of what makes Lumberyard as strong as it is.
+ Please go on mailing your thoughts to lumberyard-feedback@amazon.com
+ You can also keep up with new changes on our [blog] and leave comments to let us know what you think.
+ Get to grips with Lumberyard through our Getting Started video series. It walks through every fundamental of working with Lumberyard and lays a great groundwork for advancing to intermediate and advanced material.

[Getting Started with Amazon Lumberyard]
+ There's also a constantly expanding Lumberyard YouTube channel packed with more tutorial videos and talks. Subscribe and turn on notifications to catch every new release.

[Amazon Lumberyard on YouTube ]
+ Go further into what Lumberyard offers and how to use it with the Amazon Lumberyard documentation.

[Amazon Lumberyard documentation home]
+ Join the online community in the Lumberyard forums to learn from Lumberyard staff and users, and share your projects.

[Amazon Lumberyard forums]
+ Lumberyard players have set up an unofficial Discord. Hop in to swap tips and get assistance from fellow Lumberyard users.

[Amazon Lumberyard on Discord]

## Documentation Archive

### Documentation Archive

You can download Lumberyard documentation as a PDF for each of the versions listed below.

****

| Lumberyard Version | Guide |  |  |
| --- | --- | --- | --- |
| 2016-02-09 (1.0) | [Getting Started Guide] |  |  |
| 2016-03-10 (1.1) | [Getting Started Guide] | [User Guide] | [Developer Guide] |
| 2016-04-26 (1.2) | [Getting Started Guide] |  |  |
| 2016-06-28 (1.3) | [Getting Started Guide] | [User Guide] | [Developer Guide] |
| 2016-08-08 (1.4) | [Getting Started Guide] | [User Guide] | [Developer Guide] |
| 2016-09-22 (1.5) | [Getting Started Guide] | [User Guide] | [Developer Guide] |
| 2016-11-03 (1.6) | [Getting Started Guide] | [User Guide] | [Developer Guide] |
| 2017-01-25 (1.7) | [Getting Started Guide] | [User Guide] | [Developer Guide] |
| 2017-02-22 (1.8) | [Getting Started Guide] | [User Guide] | [Developer Guide] |
| 2017-04-25 (1.9) | [Getting Started Guide] | [User Guide] | [Developer Guide] |
| 2017-08-01 (1.10) | [Getting Started Guide] | [User Guide] | [Developer Guide] |
| 2017-09-28 (1.11) | [Getting Started Guide] | [User Guide] | [Developer Guide] |
| 2017-12-14 (1.12) | [Getting Started Guide] | [User Guide] | [Developer Guide] |
| 2018-03-15 (1.13) | [Getting Started Guide] | [User Guide] |  |
| 2018-05-11 (1.14) | [Getting Started Guide] | [User Guide] |  |
| 2018-07-27 (1.15) | [Getting Started Guide] | [User Guide] |  |
| 2018-11-13 (1.16) | [Getting Started Guide] | [User Guide] |  |
| 2018-12-18 (1.17) | [Getting Started Guide] | [User Guide] |  |
| 2019-03-14 (1.18) | [Getting Started Guide] | [User Guide] |  |
| 2019-07-25 (1.19) | [Getting Started Guide] | [User Guide] |  |
| 2019-09-12 (1.20) | [Getting Started Guide] | [User Guide] |  |
| 2019-12-13 (1.21) | [Getting Started Guide] | [User Guide] |  |
| 2020-02-14 (1.22) | [Getting Started Guide] | [User Guide] |  |
| 2020-05-14 (1.23) | [Getting Started Guide] | [User Guide] | [Legacy Guide] |
| 2020-06-25 (1.24) | [Welcome Guide] | [User Guide] |  |
| 2020-10-01 (1.25) | [Welcome Guide] | [User Guide] |  |
| 2020-12-04 (1.26) | [Welcome Guide] | [User Guide] | [Tools UI Extensions Guide] |

## Using Lumberyard Editor

### Using Lumberyard Editor

Lumberyard Editor is the main place you'll do your game development. It hands you the tools for creating, designing, and deploying your game project, and you can also run the game to try out your edits.

**Note**
If `AssetProcessor.exe` or `AssetProcessor_temp.exe` throw errors, your antivirus software may have quarantined a file—check there and whitelist whichever files are affected.

**To open Lumberyard Editor**
+ Once installation finishes, start Lumberyard Editor by whichever route you prefer:
  + On the desktop, double-click the Lumberyard Editor icon. ![[Lumberyard Editor desktop icon]]
**Note**
That desktop shortcut for Lumberyard Editor refers to the `lumberyard_installation\dev\Bin64vcxxx\Editor.exe` file matching the Visual Studio version you selected in Lumberyard Setup Assistant at setup time. Switch to a different Visual Studio version for Lumberyard later and this shortcut may stop working.
  + Within Lumberyard Setup Assistant, head to the **Summary** page and click **Launch Editor**.
  + For Visual Studio 2017, go to the `lumberyard_version\dev\Bin64vc141` directory and double-click `Editor.exe`.
  + For Visual Studio 2019, go to the `lumberyard_version\dev\Bin64vc142` directory and double-click `Editor.exe`.

On the first launch and every time you switch projects, Asset Processor runs behind the scenes, using the project configuration settings to fill the **Asset Browser**. Status messages show up before the editor appears. For more information about Asset Processor, see [Using Asset Processor](asset-pipeline-processor.md).

**Topics**
+ [Lumberyard Editor Interface](lumberyard-editor-interface.md)
+ [Using the Menu Bar](lumberyard-editor-menus.md)
+ [Using the Top Toolbar](lumberyard-editor-toolbars.md)
+ [Using the Bottom Toolbar](lumberyard-editor-toolbar-bottom.md)
+ [Using Keyboard Shortcuts](lumberyard-editor-shortcut-keys.md)
+ [Using the Viewport](lumberyard-editor-viewport.md)
+ [Using the Console Window](console-intro.md)
+ [Automating the Lumberyard Editor with the Python Editor Bindings gem](editor-automation.md)
+ [Demo and Video Capture](demo-video-capture-intro.md)
+ [Customizing Lumberyard Editor](lumberyard-editor-customizing.md)
+ [Restoring the Default Layout for Lumberyard Editor](lumberyard-editor-default-settings.md)

## Using Lumberyard Setup Assistant Batch

### Using Lumberyard Setup Assistant Batch

For server and build administrators who need a batch file that applies one consistent configuration across many machines, the command-line edition of Lumberyard Setup Assistant comes in handy.

The `SetupAssistantBatch.exe` executable lives in the `lumberyard version\dev\Tools\LmbrSetup\Win` directory, and it draws on the `SetupAssistantConfig.json` file to carry out its work.

The batch file can also create, enable, and disable capabilities and adjust your projects and gems. For more information, see Lmbr.exe.

**To use Lumberyard Setup Assistant Batch**

1. Open a command line window.

1. Move to the `Win` directory of your Lumberyard installation.

```
   cd lumberyard_version\dev\Tools\LmbrSetup\Win
   ```

1. Launch `SetupAssistantBatch.exe`, adjusting the commands to suit your needs. The list of commands appears below.

### Commands

****

| Command | Description |
| --- | --- |
| --help | Prints every command along with its description. |
| --3rdpartypath | Points the third-party directory at the supplied parameter. It defaults to the lumberyard_version\3rdParty directory. Should you relocate the third-party directory, be sure to move the 3rdParty.txt file as well. |
| --sdkpath | Points the Lumberyard SDK location at the supplied parameter. The command looks for a root that contains `Lumberyardroot.txt`. |
| --disablecapability | Turns off the capabilities you name. |
| --enablecapability | Turns on the capabilities you name. |
| --all | Turns on every capability. |
| --none | Turns off every capability. |
| --no-modify-environment | Stops Lumberyard Setup Assistant from altering your environment variables. |

### Example Commands

In the example below, the paths are set, every selected capability is cleared, and then the `rungame` capability is switched on.

```
setupassistantbatch.exe --3rdpartypath "d:\lumberyard_version\3rdParty" --sdkpath "d:\lumberyard_version\dev" --none --enablecapability rungame
```

**Note**
For the values tied to each capability, look at the `SetupAssistantConfig.json` file in the `lumberyard_version\dev` directory.

A successful run returns the exit code `0` from the program.

This next example switches off all capabilities and turns on only the compilation tasks — a setup typically used when hosting a build server:

```
setupassistantbatch.exe --none --enablecapability compilegame --enablecapability compileLumberyard --enablecapability compilesandbox
```
