# Packages Commands, Projects Commands, Thirdpartysdks Commands, Load Definition File ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Packages Commands; Projects Commands; ThirdPartySDKs Commands; Load Definition File; Localization Checklist; LyShineLua\.ShowMouseCursor; UiCursorBus; UiDropdownComponent; UiDropdownOptionComponent; UIDynamicLayoutComponent; UiLayoutCellComponent; UILayoutColumnComponent.

## Packages Commands

### Packages Commands

Using the `packages` commands requires that your workspace be set up first. Do that by running Lumberyard Setup Assistant and stepping through every part of the setup process.

The `packages` module pulls third party packages down from S3.

The `packages` module depends on the `Engines` module.

Run the command below to download a resource package from S3.

**download**

```
lmbr packages download [name] [version] [platform] [uri] [destination] (-help)

- [name] (positional argument): The name of the package you want to download.
- [version] (positional argument): the version of the package you want to download.
- [platform] (positional argument): The platform of the package you want to download.
- [uri] (positional argument): Where to look for package on remote file system.
- [destination] (positional argument): Where to unpack the package.
- (-help): Print help describing available commands/options.
```

## Projects Commands

### Projects Commands

The commands below let you create and modify game projects.

**list**
Shows every project in the current engine directory.

```
lmbr projects list
```

**create**
Builds a new project from `EmptyTemplate` (found at `dev\ProjectTemplates\EmptyTemplate`) as its template.

```
lmbr projects create project_name
```

**get-active**
Shows the active project's name.

```
lmbr projects get-active
```

**set-active**
Makes the named project active for building and running Lumberyard. This command edits `_WAF_\user_settings.options` and `bootstrap.cfg` so they point at the named project.

```
lmbr projects set-active project_name
```

**populate-appdescriptors**
Fills the appdescriptors files in from the gems list. Changing gems through the Project Configurator makes Lumberyard refresh the application descriptor files for you. After hand-editing a `gems.json` file, run this command to refresh these two application descriptor files inside a project's asset directory:
+ `dev/project_asset_directory/Config/Game.xml`
+ `dev/project_asset_directory/Config/Editor.xml`

```
lmbr projects populate-appdescriptors
```

## ThirdPartySDKs Commands

### ThirdPartySDKs Commands

Using the `thirdpartysdks` commands requires that your workspace be set up first. Do that by running Lumberyard Setup Assistant and stepping through every part of the setup process.

The `thirdpartysdks` module handles the installation states of third party SDKs. By default these live in the `\3rdParty\` directory. Should you have set a different third party SDKs path in the `SetupAssistantUserPreferences.ini` configuration file, the module instead manages the SDKs there.

The `thirdpartysdks` module depends on the following:
+ `Engines` module
+ `Capabilities` module – Pulls down only those SDKs needed by the user-enabled capabilities.
+ `Packages` module
+ `SetupAssistantUserPreferences.ini` – Path given for the `SDKSearch3rdParty` property.
+ `SetupAssistantConfig.json` – Parses out which SDK the engine requires

The commands below let you manage Lumberyard third party SDKs.

**list**
Outputs a list of the SDKs named in `SetupAssistantConfig.json` along with their availability state.

```
lmbr thirdpartysdks list (-help)
```

**setup**
Downloads and configures all Lumberyard third party SDKs according to the capabilities you currently have selected. Software installs such as FBX or the Android SDK aren't supported.

```
lmbr thirdpartysdks setup (-only <sdk1,sdk2,sdk3>) (-3rdpartypath <path>) (-help)

- (-only) (list): Specify name(s) of specific SDKs to set up (comma separated).
- (-3rdpartypath) (string): Path to your third party folder. Defaults to path in SetupAssistantUserPreferences.ini.
- (-optionals) (flag): Flag to include optional sdks. Does not work if specifying specific sdks.
- (-help): Print help describing available commands/options.
```

## Load Definition File

### Load Definition File

Loads a time of day preset `XML` file `file_name.xml` and refreshes the sky afterward. The preset file might, for example, carry the name `Time_Of_Day.xml`.

**Contents**
+ Inputs
+ Outputs

![[loaddefinitionfile, timeofdaypresetfile, loadtimeofdayfile]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node to load the time of day preset .xml file. |
| File Name | String | Path to the time of day preset `.xml` file. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Success | Boolean | Returns true if the file loads successfully. |

## Localization Checklist

### Localization Checklist

Before localization works in your game, confirm that you've taken care of the following:

1. Built a tag definition XML and dropped it inside your game project directory.

1. Built localized text XML assets for one or more languages, likewise placed inside your game project directory.

1. Set the `g_language` and `sys_localization_folder` console variables as needed.
   + `g_language` defaults to English.
   + `sys_localization_folder` has to point at a game project sub-directory where your localized text XML assets sit in language-specific sub-directories.

1. Brought up the Localization Manager in your game's startup code.

With those steps done, you can begin localizing text by handing the localized key string to the localization manager. Keep in mind that certain Lumberyard systems, the UI System among them, already try to localize text on your behalf.

## LyShineLua\.ShowMouseCursor

### LyShineLua.ShowMouseCursor

Governs whether the mouse cursor is shown. Passing `1` shows the cursor; passing `0` keeps it hidden.

**Syntax**

```
void ShowMouseCursor(bool visible)
```

## UiCursorBus

### UiCursorBus

The `UiCursorBus` holds the routines for working with the cursor in the game UI.

### IncrementVisibleCounter

Raises the UI cursor's visible counter. Pair this with a matching call to `DecrementVisibleCounter`.

**Syntax**

```
void IncrementVisibleCounter()
```

### DecrementVisibleCounter

Lowers the UI cursor's visible counter. Pair this with a matching call to `IncrementVisibleCounter`.

**Syntax**

```
void DecrementVisibleCounter()
```

### IsUiCursorVisible

Reports whether the UI cursor is shown at the moment.

**Syntax**

```
bool IsUiCursorVisible()
```

### SetUiCursor

Chooses the image used for the UI cursor.

**Syntax**

```
void SetUiCursor(const char* cursorImagePath)
```

### GetUiCursorPosition

Hands back the UI cursor's position, in pixels, measured from the top left corner of the UI overlay viewport.

**Syntax**

```
AZ::Vector2 GetUiCursorPosition()
```

## UiDropdownComponent

### UiDropdownComponent

`UiDropdownComponent` lets you build a UI dropdown menu in Amazon Lumberyard.

### UiDropdownBus

Handles messages for the `UiDropdownComponent`.

### GetValue

Hands back the dropdown's value, which is whichever option was last chosen.

**Syntax**

```
AZ::EntityId GetValue()
```

### SetValue

Assigns the dropdown's value by hand.

**Syntax**

```
void SetValue(AZ::EntityId value)
```

### GetContent

Hands back the content element that this dropdown opens out.

**Syntax**

```
AZ::EntityId GetContent()
```

### SetContent

Defines the content element that this dropdown opens out.

**Syntax**

```
void SetContent(AZ::EntityId content)
```

### GetExpandOnHover

Hands back whether this dropdown opens out by itself on hover.

**Syntax**

```
bool GetExpandOnHover()
```

### SetExpandOnHover

Chooses whether this dropdown opens out by itself on hover.

**Syntax**

```
void SetExpandOnHover(bool expandOnHover)
```

### GetWaitTime

Hands back the delay before opening out on hover and closing on exit.

**Syntax**

```
float GetWaitTime()
```

### SetWaitTime

Defines the delay before opening out on hover and closing on exit.

**Syntax**

```
void SetWaitTime(float waitTime)
```

### GetCollapseOnOutsideClick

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

### Expand

Opens out the dropdown menu.

**Syntax**

```
void Expand()
```

### Collapse

Closes the dropdown menu.

**Syntax**

```
void Collapse()
```

### GetExpandedActionName

Hands back the name of the action sent once the dropdown opens out.

**Syntax**

```
const LyShine::ActionName& GetExpandedActionName()
```

### SetExpandedActionName

Defines the name of the action sent once the dropdown opens out.

**Syntax**

```
void SetExpandedActionName(const LyShine::ActionName& actionName)
```

### GetCollapsedActionName

Hands back the name of the action sent once the dropdown closes.

**Syntax**

```
const LyShine::ActionName& GetCollapsedActionName()
```

### SetCollapsedActionName

Defines the name of the action sent once the dropdown closes.

**Syntax**

```
void SetCollapsedActionName(const LyShine::ActionName& actionName)
```

### GetOptionSelectedActionName

Hands back the name of the action sent once the dropdown's value changes.

**Syntax**

```
const LyShine::ActionName& GetOptionSelectedActionName()
```

### SetOptionSelectedActionName

Defines the name of the action sent once the dropdown's value changes.

**Syntax**

```
void SetOptionSelectedActionName(const LyShine::ActionName& actionName)
```

### UiDropdownNotificationBus

Handles notifications for the `UiDropdownComponent`.

### OnDropdownExpanded

Signals that the dropdown opened out.

**Syntax**

```
void OnDropdownExpanded()
```

### OnDropdownCollapsed

Signals that the dropdown closed.

**Syntax**

```
void OnDropdownCollapsed()
```

### OnDropdownValueChanged

Signals that an option got chosen.

**Syntax**

```
void OnDropdownValueChanged(AZ::EntityId option)
```

## UiDropdownOptionComponent

### UiDropdownOptionComponent

`UiDropdownOptionComponent` lets you build dropdown options for a UI element in Amazon Lumberyard.

### UiDropdownOptionBus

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

### UiDropdownOptionNotificationBus

Handles notifications for the `UiDropdownOptionComponent`.

### OnDropdownOptionSelected

Signals that this dropdown option got chosen.

**Syntax**

```
void OnDropdownOptionSelected()
```

## UIDynamicLayoutComponent

### UIDynamicLayoutComponent

Duplicates a prototype element until the requested count of child elements is reached.

### UiDynamicLayoutBus

Handles messages for the `UiDynamicLayoutComponent`.

### SetNumChildElements

Sets how many child elements should be generated dynamically.

**Syntax**

```
void SetNumChildElements(int numChildren)
```

## UiLayoutCellComponent

### UiLayoutCellComponent

Replaces the default values used for a layout cell.

### UiLayoutCellBus

Handles message servicing for the `UiLayoutCellComponent`.

### GetExtraHeightRatio

Gives back the element's overridden extra height ratio. When this reads –1, the ratio is left un-overridden.

**Syntax**

```
float GetExtraHeightRatio()
```

### GetExtraWidthRatio

Gives back the element's overridden extra width ratio. When this reads –1, the ratio is left un-overridden.

**Syntax**

```
float GetExtraWidthRatio()
```

### GetMinHeight

Gives back the element's overridden minimum height. When this reads –1, the height is left un-overridden.

**Syntax**

```
float GetMinHeight()
```

### GetMinWidth

Gives back the element's overridden minimum width. When this reads –1, it is left un-overridden.

**Syntax**

```
float GetMinWidth()
```

### GetTargetHeight

Gives back the element's overridden target height. When this reads –1, the height is left un-overridden.

**Syntax**

```
float GetTargetHeight()
```

### GetTargetWidth

Gives back the element's overridden target width. A reading of -1 leaves it un-overridden.

**Syntax**

```
float GetTargetWidth()
```

### SetExtraHeightRatio

Assigns the element's overridden extra height ratio. Pass –1 to skip overriding.

**Syntax**

```
void SetExtraHeightRatio(float height)
```

### SetExtraWidthRatio

Assigns the element's overridden extra width ratio. Pass –1 to skip overriding.

**Syntax**

```
void SetExtraWidthRatio(float width)
```

### SetMinHeight

Assigns the element's overridden minimum height. Pass –1 to skip overriding.

**Syntax**

```
void SetMinHeight(float height)
```

### SetMinWidth

Assigns the element's overridden minimum width. Pass –1 to skip overriding.

**Syntax**

```
void SetMinWidth(float width)
```

### SetTargetHeight

Assigns the element's overridden target height. Pass –1 to skip overriding.

**Syntax**

```
void SetTargetHeight(float height)
```

### SetTargetWidth

Assigns the element's overridden target width. Pass –1 to skip overriding.

**Syntax**

```
void SetTargetWidth(float width)
```

## UILayoutColumnComponent

### UILayoutColumnComponent

Manages how a column layout behaves.

### UiLayoutColumnBus

Handles message servicing for the `UiLayoutColumnComponent`.

### GetOrder

Gives back this layout's vertical order.

**Syntax**

```
eUiVerticalOrder GetOrder()
```

These are the choices for `eUiVerticalOrder`.

```
enum eUiVerticalOrder
    {
        eUiVerticalOrder_TopToBottom,
        eUiVerticalOrder_BottomToTop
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

Assigns this layout's vertical order.

**Syntax**

```
void SetOrder(eUiVerticalOrder order)
```

For the `eUiVerticalOrder` choices, refer to [GetOrder](#lua-scripting-ces-api-ui-uilayoutcolumncomponent-uilayoutcolumnbus-getorder).

### SetPadding

Assigns, in the pixel value given, the padding kept inside the element's edges.

**Syntax**

```
void SetPadding(UiPadding padding)
```

For the `UiPadding` choices, refer to [GetPadding](#lua-scripting-ces-api-ui-uilayoutcolumncomponent-uilayoutcolumnbus-getpadding).

### SetSpacing

Assigns, in the pixel value given, the gap between child elements.

**Syntax**

```
void SetSpacing(float spacing)
```
