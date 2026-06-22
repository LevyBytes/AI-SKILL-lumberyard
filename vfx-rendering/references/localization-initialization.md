# Localization Initialization, Localizing Game Projects, Ui System Localization Features, Uiimagecomponent ...

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Localization Initialization; Localizing Game Projects; UI System Localization Features; UIImageComponent; Properties Table.

## Localization Initialization

### Localization Initialization

To bring the localization system online, you need the following:
+ C++ call to initialize the Localization Manager at game startup
+ Tag Definition XML
+ Localized text XML

### Localization Manager

When the game starts, you have to initialize the **Localization Manager** (`ILocalizationManager`) using the tag definition XML.

As an example, here's a code snippet drawn from `dev/SamplesProject/Gem/Code/Source/Core/GameplaySampleGame.cpp` inside the Samples Project:

```
void LoadLocalizationData()
    {
        ILocalizationManager* pLocMan = GetISystem()->GetLocalizationManager();
        if (pLocMan)
        {
            AZStd::string localizationXml("libs/localization/localization.xml");
            if (pLocMan->InitLocalizationData(localizationXml.c_str()))
            {
                const bool initLocSuccess = pLocMan->LoadLocalizationDataByTag("init");
                AZ_Error("Localization", initLocSuccess, "LoadLocalizationData() failed to load localization file=%s", localizationXml.c_str());
            }
        }
    }
```

What the code sample above accomplishes:
+ Initializes the localization manager with the tag definition XML.
+ Loads every localized text XML for the current language that's grouped under the `init` tag inside the tag definition XML.

### Console Variables

These two console variables, or CVars, have an effect on the localization system:

`g_language`
The name of the language the game is currently using. Defaults to **English**.

`sys_localization_folder`
The directory searched for localization assets. It holds either language PAK files or 'loose' localized text XML files.

For instance, in the Samples Project the game config file `/dev/SamplesProject/game.cfg` sets `sys_localization_folder` to `Localization`. Given the game's directory structure, that puts the location at `dev/SamplesProject/Localization`.

### Localizing Text

Once the localization manager is properly initialized, you can localize text into the current language. You do so by handing in the localization key you want localized.

For example:

```
string locText;
gEnv->pSystem->GetLocalizationManager()->LocalizeString("@ui_Hello", locText);
```

Provided the key `@ui_Hello` has a localization for the current language, `locText` ends up holding the Unicode (UTF8) encoding of the localized value stored in the localized text XML.

### UiTextComponent

Lumberyard's UI System, which lives in the LyShine Gem and is installed by default, includes a text component that automatically localizes text for you. Entering a valid localized text key (`@ui_Hello`, as in the previous example) prompts the engine to swap the rendered string's contents for the localized text. That key has to be localized for the current language.

For source-code examples of calls into the localization manager, open `ui/Gems/LyShine/Code/Source/UiTextComponent.cpp`.

## Localizing Game Projects

### Localizing Game Projects

Lumberyard's localization system lets you build multiple-language, region-specific editions of your game.

The system supports Unicode keyboard input along with language-specific loading of font assets.

It enables you to do the following:
+ Readily change localization assets and definitions, which are kept in XML files.
+ Load and unload localized text assets on demand. Such assets are grouped under tags of your choosing.
+ Pull localized text in through the UI system's text component.
+ Lean on the UI Editor to preview your UI across several languages quickly.
+ Tailor the font texture configuration so the engine can render a great many unique characters or glyphs.

### Configuring and Loading Localization Data

Lumberyard works with two principal kinds of localization XML asset:
+ Tag definition XML
+ Localized text XML

Once your assets are prepared and sitting in the preferred spot, consult the Localization System documentation to confirm your game is set to use them.

A game project's default language is English. To switch languages, see Console Variables.

### Tag Definition XML

The **Tag Definition XML** file collects localized text XML files under tag names. It has to be loaded in C++ at runtime, generally during startup.

Here's a look at how the tag definition XML file is laid out:

```
<localization>
	<init>
		<entry>text_ui_menus.xml</entry>
	</init>
    <singleplayer>
        <entry>text_ui_sp_dialog.xml</entry>
	</singleplayer>
	<multiplayer>
        <entry>text_ui_mp_dialog.xml</entry>
	</multiplayer>
</localization>
```

This file belongs inside your game project directory. In the Samples Project, for example, it's at `dev/SamplesProject/libs/Localization/localization.xml`. That said, its exact placement doesn't matter so long as the localization manager can load it at runtime. See Localization Initialization for more.

### Localized text XML

**Localized text XML** files hold the text resources for one particular language. This lets your game project refer to the localization keys, which prompts the localization system to hand back the matching value for whichever language is currently set. See Localizing Text for more.

These files can be edited by hand, in Microsoft Excel, or with most industry-standard CAT tools.

For a sample of an English localized text XML, open `dev/SamplesProject/Localization/English_xml/text_ui_menus.xml`.

For the same localized text XML in Korean, open `dev/SamplesProject/Localization/Korean_xml/text_ui_menus.xml`.

## UI System Localization Features

### UI System Localization Features

Out of the box, every **Text** component value gets handed to the Localization Manager to be localized. When a **Text** component's value lines up with a localization key for the language currently loaded, the localized text is what gets rendered.

For a sample, open the **Samples Project**. From the **UI Editor**, load this UI canvas: `dev/Gems/LyShineExamples/Assets/UI/Canvases/LyShineExamples/Localization/Text.uicanvas`.

Testing a UI canvas that holds localized text is quick. To switch the active language inside the **UI Editor**, choose **View**, **Set Current Language**.

![[In the UI Editor, choose View, Set Current Language]]

## UIImageComponent

### UIImageComponent

Manages the sprites, images, and textures shown by an element.

### UiImageBus

Handles message servicing for the `UiImageComponent`.

### GetColor

Retrieves the color tint applied to the image.

**Syntax**

```
AZ::Color GetColor()
```

### SetColor

Assigns the color tint applied to the image.

**Syntax**

```
void SetColor(const AZ::Color& color)
```

### GetSpritePathname

Retrieves where the image displayed by the element is sourced from.

**Syntax**

```
AZStd::string GetSpritePathname()
```

### SetSpritePathname

Assigns where the image displayed by the element is sourced from.

**Syntax**

```
void SetSpritePathname(AZStd::string spritePath)
```

### GetRenderTargetName

Retrieves the render target name tied to the sprite.

**Syntax**

```
AZStd::string GetRenderTargetName()
```

### SetRenderTargetName

Assigns the render target name tied to the sprite.

**Syntax**

```
void SetRenderTargetName(AZStd::string renderTargetName)
```

### GetSpriteType

Retrieves which sprite type is in use.

**Syntax**

```
eUiSpriteType GetSpriteType()
```

These are the sprite types you can choose from.

```
enum eUiSpriteType
    {
        eUiSpriteType_SpriteAsset,
        eUiSpriteType_RenderTarget
    };
```

### SetSpriteType

Assigns which sprite type is in use.

**Syntax**

```
void SetSpriteType(eUiSpriteType spriteType)
```

To review the available sprite types, refer to [GetSpriteType](#lua-scripting-ces-api-ui-uiimagecomponent-uiimagebus-getspritetype).

### GetImageType

Retrieves which image type is in use. This governs the way the texture or sprite maps onto the image rectangle.

**Syntax**

```
eUiImageType GetImageType()
```

The choices available for `eUiImageType` are listed here.

```
enum eUiImageType
    {
        eUiImageType_Stretched,
        eUiImageType_Sliced,
        eUiImageType_Fixed,
        eUiImageType_Tiled,
        eUiImageType_StretchedToFit,
        eUiImageType_StretchedToFill
    };
```

### SetImageType

Assigns which image type is in use. This governs the way the texture or sprite maps onto the image rectangle.

**Syntax**

```
void SetImageType(eUiImageType imageType)
```

For the `eUiImageType` choices, refer to [GetImageType](#lua-scripting-ces-api-ui-uiimagecomponent-uiimagebus-getimagetype).

### GetFillType

Retrieves the image's **Fill Type**. The **Fill Type** controls how the image component gets filled.

**Syntax**

```
eUiFillType GetFillType()
```

The choices available for `eUiFillType` are listed here.

```
enum eUiFillType
    {
        eUiFillType_None,
        eUiFillType_Linear,
        eUiFillType_Radial,
        eUiFillType_RadialCorner,
        eUiFillType_RadialEdge
    };
```

### SetFillType

Assigns the image's **Fill Type**. The **Fill Type** controls how the image component gets filled.

**Syntax**

```
void SetFillType(eUiFillType fillType)
```

For the `eUiFillType` choices, refer to [GetFillType](#lua-scripting-ces-api-ui-uiimagecomponent-uiimagebus-getfilltype).

### GetFillAmount

Retrieves the **Fill Amount**, a float ranging from zero to one. A value of `1.00` means the image is filled entirely, while `0.00` leaves none of it filled.

**Syntax**

```
float GetFillAmount()
```

### SetFillAmount

Assigns the **Fill Amount**.

**Syntax**

```
void SetFillAmount(float fillAmount)
```

### GetRadialFillStartAngle

Retrieves, in degrees measured clockwise, the angle at which the **Radial Fill** begins. At `0`, the start sits at the top center of the image.

**Syntax**

```
float GetRadialFillStartAngle()
```

### SetRadialFillStartAngle

Assigns the angle at which the **Radial Fill** begins.

**Syntax**

```
void SetRadialFillStartAngle(float radialFillStartAngle)
```

### GetCornerFillOrigin

Retrieves the image's **Corner Fill** origin.

**Syntax**

```
eUiFillCornerOrigin GetCornerFillOrigin()
```

The choices available for `eUiFillCornerOrigin` are listed here.

```
enum eUiFillCornerOrigin
    {
        eUiFillCornerOrigin_TopLeft,
        eUiFillCornerOrigin_TopRight,
        eUiFillCornerOrigin_BottomRight,
        eUiFillCornerOrigin_BottomLeft
    };
```

### SetCornerFillOrigin

Assigns the image's **Corner Fill** origin.

**Syntax**

```
void SetCornerFillOrigin(eUiFillCornerOrigin cornerFillOrigin)
```

For the `eUiFillCornerOrigin` choices, refer to [GetCornerFillOrigin](#lua-scripting-ces-api-ui-uiimagecomponent-uiimagebus-getcornerfillorigin).

### GetEdgeFillOrigin

Retrieves the image's **Edge Fill** origin.

**Syntax**

```
eUiFillEdgeOrigin GetEdgeFillOrigin()
```

The choices available for `eUiFillEdgeOrigin` are listed here.

```
enum eUiFillEdgeOrigin
    {
        eUiFillEdgeOrigin_Left,
        eUiFillEdgeOrigin_Top,
        eUiFillEdgeOrigin_Right,
        eUiFillEdgeOrigin_Bottom
    };
```

### SetEdgeFillOrigin

Assigns the image's **Edge Fill** origin.

**Syntax**

```
void SetEdgeFillOrigin(eUiFillEdgeOrigin edgeFillOrigin)
```

For the `eUiFillEdgeOrigin` choices, refer to [GetEdgeFillOrigin](#lua-scripting-ces-api-ui-uiimagecomponent-uiimagebus-getedgefillorigin).

### GetFillClockwise

Retrieves whether radial fill runs clockwise on the image.

**Syntax**

```
bool GetFillClockwise()
```

### SetFillClockwise

Assigns whether radial fill runs clockwise on the image.

**Syntax**

```
void SetFillClockwise(bool fillClockwise)
```

### GetFillCenter

Retrieves whether a sliced image has its center filled.

**Syntax**

```
bool GetFillCenter()
```

### SetFillCenter

Assigns whether a sliced image has its center filled.

**Syntax**

```
void SetFillCenter(bool fillCenter)
```

### SetSpriteSheetCellIndex

Assigns which sprite sheet cell index the image component shows.

**Syntax**

```
void SetSpriteSheetCellIndex(AZ::u32 index)
```

### GetSpriteSheetCellIndex

Retrieves the sprite sheet cell index the image component is presently showing.

**Syntax**

```
AZ::u32 GetSpriteSheetCellIndex()
```

### GetSpriteSheetCellCount

Retrieves how many cells the sprite sheet contains.

When this component has no image file attached, the result is `0`.

When an image file is attached yet not set up as a sprite sheet, the result is `1`.

**Syntax**

```
AZ::u32 GetSpriteSheetCellCount()
```

### GetSpriteSheetCellAlias

Retrieves the alias string tied to the supplied sprite sheet cell index.

When no alias is set up or none is available, an empty string comes back.

**Syntax**

```
AZStd::string GetSpriteSheetCellAlias(AZ::u32 index)
```

### SetSpriteSheetCellAlias

For a cell index that is valid within the sprite sheet image on the image component, set that cell's alias string.

**Syntax**

```
void SetSpriteSheetCellAlias(AZ::u32 index, AZStd::string alias)
```

### GetSpriteSheetCellIndexFromAlias

For an alias string matching a cell's alias inside the component's sprite sheet image, give back that cell's index value.

**Note**
Only the first sprite sheet cell that matches the supplied string is returned. Once that first match is located, any later cells sharing the same alias are ignored.

**Syntax**

```
AZ::u32 GetSpriteSheetCellIndexFromAlias(AZStd::string alias)
```

## Properties Table

### Properties Table

The `Properties` table sets up the editor interface used to tailor a script's behavior. Through it you can adjust numeric values, pick states, and switch flags on or off. It can even hand over a reference to entities that your script works with.

Whatever properties sit inside the `Properties` table are surfaced to the editor. Anything placed outside that table stays private and never appears in the editor.

The following example shows a properties table drawn from the **Controllable Chicken** sample level.

```
-- Example Properties Table
local ChickenMannequinControllerSM =
{
    Properties =
    {
        MoveSpeed = { default = 3.0, description = "How fast the chicken moves.", suffix = " m/s" },
        RotationSpeed = { default = 360.0, description = "How fast (in degrees per second) the chicken can turn.", suffix = " deg/sec"},
        CameraFollowDistance = {default = 5.0, description = "Distance (in meters) from which camera follows character."},
        CameraFollowHeight = {default = 1.0, description = "Height (in meters) from which camera follows character."},
        CameraLerpSpeed = {default = 5.0, description = "Coefficient for how tightly camera follows character."},
        Camera = { default = EntityId() },
        InitialState = "Idle",
        DebugStateMachine = false,
    },
...
```

This yields the **Properties** user interface below inside Lumberyard Editor:

The kind of value you set as the default decides how the property is rendered in the editor user interface. You can refine that rendering further by listing extra attributes in table form. Every property type accepts a description field, which surfaces when you hover the pointer over the property name in the editor.

### Supported Types

This section covers the types a property may take.

### Boolean Values (True, False)

Boolean values appear in the following examples.

```
DebugMovement = false,
AllowMovement = { default = true, description = "Allow or restrict movement of the object." },
```

Within Lumberyard Editor, a check box stands in for a Boolean value.

### Numeric Values (Integer or Floating Point Numbers)

Numeric values appear in the following examples.

```
Count = 5,
Velocity = { default = 1.0, suffix = "m/s", description = "Initial Velocity Of The Object" },
Distance = { default = 5.0, min = 2.0, max = 10.0, step = 2.0, suffix = "m", description = "The Distance An Object Can Travel In Meters" },
```

Within Lumberyard Editor, a numeric value shows up as an edit field paired with increase/decrease arrows. With numeric values you can:
+ Supply a custom suffix that labels the units.
+ Fix minimum and maximum bounds.
+ Supply a step value (how far the value moves each time the user clicks the arrows on the right edge of the edit field).

### Strings

String values appear in the following examples.

```
DebugPrefix = "d_",
Name = { default = "Default Name", description = "The name of the entity" },
StartingState = { "Idle", description = "Specify the starting state. Valid starting states are Idle and Fidget" },
```

Within Lumberyard Editor, a text edit box stands in for a string value.

### Reflected Classes

Any class reflected to both the `BehaviorContext` and the `EditContext` works as a property. The `EntityId` type, which points at other entities, makes a fine example.

```
-- Entity Examples
ParentEntity = { default = EntityId(), description = "The Entity that this one will follow"},
Target = EntityId()
```

Whatever editor the reflected type defaults to becomes its editor representation. For `EntityId`, for instance, that is the entity reference picker. For the majority of reflected types, it is a tree showing the type's properties.

### Arrays

A property can hold resizable arrays of any of the types above. Build a simple array by declaring the default value as a keyless table of values. The property definitions in the code below, for example, generate the properties pictured afterward.

```
local ExampleScript = {
      Properties = {
          Speed = 4,
          ExampleArray = { default = { 1, 2, 3, 4 } },
      }
}
return ExampleScript
```

Inside the Entity Inspector, the green **+** and red **X** icons let you add and drop entries on the fly. You can likewise call `EntityId()` to turn the array elements into entity references, as the following example from the `lumberyard_version\dev\Gems\LyShineExamples\Assets\UI\Scripts\LyShineExamples\Image\ImageFillTypes.lua` file shows.

```
local ImageFillTypes =
{
	Properties =
	{
		FilledImages = { default = { EntityId(), EntityId(), EntityId(), EntityId() } },
		Dropdowns = { default = { EntityId(), EntityId(), EntityId(), EntityId() } },
		RadialStartAngleSlider = { default = EntityId() },
		SpriteRadioButtonGroup = { default = EntityId() },
	},
}
...
```

### Grouping Properties

The code example below demonstrates using variables within the `Properties` table to expose named groupings of properties.

```
local Test = {
	Properties = {
		Movement = {
			TopSpeed = 4,
			Acceleration = 2,
			TurnSpeed = 12,

},
		Combat = {
			ProjectileDamage = 50,
			RateOfFire = 3,
			AmmoCapacity = 12,
		},
	}
}
return Test
```

Once rendered in the UI, both the property groupings and the properties land in alphabetical order, no matter how they sit in the code.

### Attributes

Attach attributes to a property by setting them next to the default value within a property table. The keys of these attributes ignore case. The common attributes below can be attached to any property.

**Common Attributes**

| Attribute | Description |
| --- | --- |
| Description | A string holding the tool tip text shown for the property. |
| UI | Names (overrides) the UI handler the property relies on. |
