# Script Canvas And The Behavior Context, Script Canvas Node Reference, Set Time, Setting Daytime Atmospheric Effects ...

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Script Canvas and the Behavior Context; Script Canvas Node Reference; Set Time; Setting Daytime Atmospheric Effects; Setting Sun Parameters and Console Variables; Setting Sun Shadow Settings; Importing a Megaterrain Texture; Adding Fog Beneath Water; Tracking File Access; Image.

## Script Canvas and the Behavior Context

### Script Canvas and the Behavior Context

**Topics**
+ [The Light Component and Script Canvas](#script-canvas-behavior-context-light-component)
+ [Objects: The PhysicsComponent Example](#script-canvas-behavior-context-physicscomponent)
+ [Displaying EBus Event Parameter Names in Script Canvas Nodes](#script-canvas-behavior-context-parameter-names)
+ [Common Programming Problems](#script-canvas-behavior-context-common-programming-problems)

By way of the behavior context, Script Canvas lets you surface runtime code inside a visual authoring environment. Alongside this topic, we'd also suggest reading the [Programmer's Guide to Entities and Components](component-entity-system-pg-intro.md) and [Behavior Context](component-entity-system-reflection-behavior-context.md).

How Script Canvas and the behavior context relate in Amazon Lumberyard is laid out in the code architecture diagram below.

![[Script Canvas code architecture]]

The core Script Canvas code compiles as a static library linked into both the dependent gem and the editor gem. That keeps the run-time code footprint down to the bare minimum needed to run a Script Canvas graph, while letting the Script Canvas Editor Gem hold all the code that authoring and developing such graphs demands.

Script Canvas is built to draw on behavior context reflection and to reach the same objects and [EBus](ebus-intro.md) that Lua can. Going through the behavior context means there's no Script Canvas–specific code for you to write. Even so, it matters that the way your code is reflected to the behavior context stays sensible in a visual scripting setting.

Using the behavior context for Script Canvas brings these upsides:
+ Anything exposed through the behavior context is reachable from Lua too (and from any other scripting solution bound to the behavior context).
+ Decoupled, event-driven programming styles become easier to adopt thanks to the EBus system.
+ Script Canvas can tap any functionality exposed to the behavior context, even functionality originating in other gems — so reflecting code to the behavior context lets gems extend Script Canvas.
+ Once gems are reflected to the behavior context, there's no longer any reason to wire gem dependencies into Script Canvas.

### The Light Component and Script Canvas

To help you better grasp how the behavior context and Script Canvas relate, this section looks at the rather simple Light component and shows how its behavior context reflection becomes Script Canvas nodes.

The Light component is what gives an entity a light. You shape that light by setting parameters like color, intensity, and radius, and you can switch the Light component on or off and react to those events as they happen.

Talking to an entity's Light component happens over two EBuses: `LightComponentRequestBus` and `LightComponentNotificationBus`.

A request bus offers methods you can call on an entity. When an entity carries a Light component, that component implements the behavior of the requests directed at it.

Here are some of the requests you can make on a Light Component. For the source code, see the file `dev\Gems\LmbrCentral\Code\include\LmbrCentral\Rendering\LightComponentBus.h`.

```
//! Turns light on. Returns true if the light was successfully turned on
virtual bool TurnOnLight() { return false; }
//! Turns light off. Returns true if the light was successfully turned off
virtual bool TurnOffLight() { return false; }
//! Toggles light state.
virtual void ToggleLight() {}
```

These requests belong to the `LightComponentRequestBus`, and their behavior is implemented by `LightComponent`.

For these requests to be usable from scripting, they have to be reflected to the behavior context, which happens in `LightComponent::Reflect`. The source code lives in the file `dev\Gems\LmbrCentral\Code\Source\Rendering\LightComponent.cpp`.

```
behaviorContext->EBus<LightComponentRequestBus>("Light", "LightComponentRequestBus")
    ->Attribute(AZ::Script::Attributes::Category, "Rendering")
    ->Event("TurnOn", &LightComponentRequestBus::Events::TurnOnLight, "TurnOnLight")
    ->Event("TurnOff", &LightComponentRequestBus::Events::TurnOffLight, "TurnOffLight")
    ->Event("Toggle", &LightComponentRequestBus::Events::ToggleLight, "ToggleLight")
```

When Script Canvas inspects the behavior context, it picks up these bindings and generates the matching nodes for you automatically.

![[Light component nodes in Script Canvas]]

EBuses are what you use to talk to an entity's components, and reaching one calls for an address. Every component EBus derives from `AZ::ComponentBus`, which is addressed by an ID of type `AZ::EntityId`. That's why every node coming from a component EBus has an entry slot for an `EntityID`. Seeing `Self` in the `EntityID` field means the `EntityID` of the entity that owns the Script Canvas graph, though you can reassign that ID to another entity or even set it to an invalid entity ID.

![[Self EntityID]]

`LightComponentNotificationBus` is the other bus the Light component reflects to the behavior context. The source code below also lives in the file `dev\Gems\LmbrCentral\Code\Source\Rendering\LightComponent.cpp`.

```
behaviorContext->EBus<LightComponentNotificationBus>("LightNotification", "LightComponentNotificationBus", "Notifications for the Light Components")
    ->Attribute(AZ::Script::Attributes::Category, "Rendering")
    ->Handler<BehaviorLightComponentNotificationBusHandler>();
```

Notification buses go by another name, *event handlers*. You put these event handlers on a component to react to the events that befall it. As part of reflecting to the behavior context, the code above states that the `BehaviorLightComponentNotificationBusHandler` handles events for the Light component.

The binding for the `BehaviorLightComponentNotificationBusHandler` appears in the code below, which defines two events, `LightTurnedOn` and `LightTurnedOff`.

```
class BehaviorLightComponentNotificationBusHandler : public LightComponentNotificationBus::Handler, public AZ::BehaviorEBusHandler
{
public:
    AZ_EBUS_BEHAVIOR_BINDER(BehaviorLightComponentNotificationBusHandler, "{969C5B17-10D1-41DB-8123-6664FA64B4E9}", AZ::SystemAllocator,
        LightTurnedOn, LightTurnedOff);
    // Sent when the light is turned on.
    void LightTurnedOn() override
    {
        Call(FN_LightTurnedOn);
    }
    // Sent when the light is turned off.
    void LightTurnedOff() override
    {
        Call(FN_LightTurnedOff);
    }
};
```

Script Canvas offers a node that opens up all of an EBus's events to you, so you can handle whichever ones interest you.

![[Light notification bus]]

### Objects: The PhysicsComponent Example

Objects reflected to the behavior context become available in Script Canvas as well, surfacing there in the form of variables.

While the Light component supplies no objects, the `PhysicsComponent` shows what a behavior-context-reflected object looks like. Reflected there, the `Collision` class becomes a behavior context object you can reach through variables in Script Canvas. The source code below can be found in the file `dev\Gems\LmbrCentral\Code\Source\Physics\PhysicsComponent.cpp`.

```
using Collision = PhysicsComponentNotifications::Collision;
// Information about a collision event
behaviorContext->Class<Collision>()
    ->Attribute(AZ::Script::Attributes::Storage, AZ::Script::Attributes::StorageType::Value)
    ->Property("entity", BehaviorValueProperty(&Collision::m_entity))
    ->Property("position", BehaviorValueProperty(&Collision::m_position))
    ->Property("normal", BehaviorValueProperty(&Collision::m_normal))
    ->Property("impulse", BehaviorValueProperty(&Collision::m_impulse))
    ->Property("velocities", BehaviorValueGetter(&Collision::m_velocities), nullptr)
    ->Property("masses", BehaviorValueGetter(&Collision::m_masses), nullptr)
    ->Property("surfaces", BehaviorValueGetter(&Collision::m_surfaces), nullptr)
     ;
```

**Note**
Throughout the Script Canvas preview release, a property has to supply both a getter and a setter to be reachable on a Script Canvas node. Containers such as vectors aren't supported yet, which is why velocities, masses, and surfaces provide no setter.

Most object variables come to be set as the result of an event. With the `Collision` example above, the `Collision` variable is the value the `OnCollision` event returns.

![[Collision variable]]

The graph below can be used to set the collision variable:

![[Setting the Collision variable]]

### Displaying EBus Event Parameter Names in Script Canvas Nodes

So that parameter names show up correctly for your EBus events, be sure to give custom names when you reflect those events to the behavior context.

Skip naming the parameters and they fall back to default display names such as "1", "2", or "3", as in the image below:

![[Default parameter names displayed]]

The event node in that image came out of the following code:

```
if (auto behaviorContext =
    azrtti_cast < AZ::BehaviorContext * >(reflectContext))
{
    behaviorContext->EBus < MyBus > ("MyBus")
      // This is the category that appears in the Node Palette window
      ->Attribute (AZ::Script::Attributes::Category,
		   "Rendering")->Event ("SomeEvent",
					&MyBus::Events::SomeEvent);
}
```

This next version of the same code attaches the parameter names `FirstParam` and `SecondParam`, plus matching tooltip text, to the `Event` function:

```
if (auto behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflectContext))
{
    behaviorContext->EBus<MyBus>("MyBus")
        // This is the category that appears in the Node Palette window
        ->Attribute(AZ::Script::Attributes::Category, "Rendering")
        ->Event("SomeEvent", &MyBus::Events::SomeEvent, { { { "FirstParam" , "First Param Tooltip" }, { "SecondParam", "Second Param Tooltip" } } });
}
```

Over in the node palette window, the parameter names now read exactly as specified:

![[Specified parameter names displayed]]

**Alternate Syntax**
There's also this alternate syntax, which builds the parameter override instances first and then hands them to the `Event` function:

```
if (auto behaviorContext = azrtti_cast<AZ::BehaviorContext*>(reflectContext))
{
    AZ::BehaviorParameterOverrides someEventParam1 = { "FirstParam", "First Param Tooltip" };
    AZ::BehaviorParameterOverrides someEventParam2 = { "SecondParam", "Second Param Tooltip" };
    behaviorContext->EBus<MyBus>("MyBus")
        // This is the category that appears in the Node Palette window
        ->Attribute(AZ::Script::Attributes::Category, "Rendering")
        ->Event("SomeEvent", &MyBus::Events::SomeEvent, { {someEventParam1, someEventParam2} });
}
```

### Common Programming Problems

Below are a few problems that crop up often when programming with Script Canvas and the behavior context.

**I reflected my class to the behavior context, but it doesn't appear in Script Canvas.**
Both the serialization context and the behavior context share the same `Reflect` function:

```
Reflect(AZ::ReflectContext*)
```

A frequent slip is letting the reflection scopes run together — for example, tucking the `BehaviorContext` reflection inside the `SerializeContext` scope. The code examples below contrast the problem with the fix.

**Problem**

```
void Example::Reflect(AZ::ReflectContext* context)
{
    if (AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
    {
        serializeContext->Class<Example>()
            ->Version(1)
            ;

// Problem! BehaviorContext is inside the SerializeContext scope and will not get reflected.
        if (AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(context))
        {
            behaviorContext->Class<Example>()
                ->Method("IsValid", &Example::IsValid)
                ;
        }
    }
}
```

**Solution**

```
void Example::Reflect(AZ::ReflectContext* context)
{
    if (AZ::SerializeContext* serializeContext = azrtti_cast<AZ::SerializeContext*>(context))
    {
        serializeContext->Class<Example>()
            ->Version(1)
            ;
    }

// Correct! Each context requires its own scope as this function is called multiple times (once per context)
    if (AZ::BehaviorContext* behaviorContext = azrtti_cast<AZ::BehaviorContext*>(context))
    {
        behaviorContext->Class<Example>()
            ->Method("IsValid", &Example::IsValid)
            ;
     }
}
```

**I exposed a new EBus to the Behavior Context, but my handler is not getting called.**
Say you built an EBus handler and exposed it to script correctly, yet the event never fires when you try to receive it in Script Canvas.

The culprit is an easy thing to overlook: a freshly implemented EBus handler has to be connected before it can receive any events. The remedy is to make sure your component connects to the bus, as in this example:

```
MyBus::BusConnect()
```

Depending on which kind of bus it is, you may need to give an ID to connect to. For more, see [Working with the Event Bus (EBus) system](ebus-intro.md).

## Script Canvas Node Reference

### Script Canvas Node Reference

Here you'll find the assorted kinds of **Script Canvas** editor nodes, what each is for, and the inputs and outputs they carry.

**Tip**
Hovering over a node name or its parameters, whether on the **Node Palette** or out on the canvas, surfaces extra detail.

**Topics**
+ [Rendering Nodes](script-canvas-rendering-nodes.md)

By default, a handful of nodes stay out of sight in the **Script Canvas** editor view.

**To show hidden nodes in the **Script Canvas** editor**

1. In Lumberyard Editor, choose **Tools**, **Script Canvas**.

1. From the **Script Canvas** editor, choose **Edit**, **Settings**, **Global Preferences**.

1. In the **Global Preferences** window, choose **Show nodes excluded from preview**.

## Set Time

### Set Time

Assigns a value to the time of day system's clock. Times are given as decimals running from `0.0` to `24.0` — `13.75`, for example, stands for 1:45 P.M., while `0.0` or `24.0` stands for 12:00 A.M. Once you've set it, the time of day keeps moving along at whatever the speed setting dictates.

**Contents**
+ Inputs
+ Outputs

### Inputs

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Time | Number | Time of day in hours. Default value: `0` Valid values: `0.0` to `24.0` |
| Force Update | Boolean | If `true`, the entire sky updates immediately in the current frame; otherwise, the sky is rendered across several frames. Default value: `False` |

### Outputs

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Setting Daytime Atmospheric Effects

### Setting Daytime Atmospheric Effects

For dynamic daytime sky atmosphere, you tune sun and light-scattering settings that govern how distant objects look as they shift color from atmospheric interference. These settings don't directly drive object rendering or the colors and intensities of environment lighting.

**To set daytime atmospheric effects**

1. From Lumberyard Editor, open **Tools**, **Other**, **Time Of Day**.

1. Within the **Parameters** pane, under **Sky Light**, tune the [Sky Light Parameters](sky-tod-parameters.md#sky-light-time-of-day-parameters) however you need.

1. Close the **Time of Day** editor.

## Setting Sun Parameters and Console Variables

### Setting Sun Parameters and Console Variables

You get to specify how the sun shows up in the daytime sky.

**To set sun parameters**

1. From Lumberyard Editor, open **Tools**, **Other**, **Time Of Day**.

1. Within the **Parameters** pane, under **Sun**, tune the [Sun Parameters](sky-tod-parameters.md#sun-time-of-day-parameters) however you need.

1. Close the **Time of Day** editor.

You also get to specify how the sun is rendered in the daytime sky.

**To set console variables for sun rendering behavior**

1. From Lumberyard Editor, in the **Console** pane, click the icon at the bottom left.

1. Within the **Console Variables** window, look up and set the console variables below to govern how the sun renders. See [Using the Console Window](console-intro.md) for more details.
****
[[See the AWS documentation website for more details]]

## Setting Sun Shadow Settings

### Setting Sun Shadow Settings

You get to specify how sun shadows look in your level.

**To set sun shadow settings**

1. From Lumberyard Editor, open **Tools**, **Terrain Tool**.

1. Choose **Environment**.

1. Beneath **EnvState**, tune the parameters below however you need:
   + **Sun shadows min spec** – Sets the lowest system spec that still casts sun shadows.
   + **Sun shadows additional cascade min spec** – Sets the lowest system spec that still renders an extra sun shadow cascade at a greater viewing distance.

## Importing a Megaterrain Texture

### Importing a Megaterrain Texture

A megaterrain texture — also called a color map — spans some or all of the terrain. Visible from far off, it gives you broad, sweeping views. The closer the camera gets to the ground, the more this texture yields to the finer terrain textures.

You can bring in data tile by tile, but the more typical approach is one single megaterrain texture covering the whole terrain.

**Note**
Tile edges are not matched or corrected by Lumberyard. Author your tile data so that the edges of neighboring tiles line up, or your level may show visible seams. For megatexture terrains, only the BMP image format is supported.

**To import a megaterrain texture**

1. From Lumberyard Editor, pick **Tools**, **Terrain Editor**.

1. Inside the **Terrain Editor**, pick **Tools**, **Export/Import Megaterrain Texture**.

1. Click and drag to mark the tiles you're after.

1. Choose **Import**, pick your megaterrain texture file, and then choose **Open**.

## Adding Fog Beneath Water

### Adding Fog Beneath Water

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

You can lay convincing fog under water surfaces. For more on Lumberyard's fog system, see [Fog Systems](rendering-graphics-fog-intro.md).

**To add fog beneath water**

1. In your level, click the water volume entity you want to fog.

1. On the **Objects** tab of the **Rollup Bar**, choose **Area**, **WaterVolume**, **WaterVolume Params**, and adjust these parameters as needed.
**FogDensity**
Sets how thick the fog looks.
**FogColor**
Picks the fog color.
**FogColorMultiplier**
Controls how bright the fog color appears.
**FogColorAffectedBySun**
Lets the [Setting Sun Parameters and Console Variables](sky-day-sun-params.md) **Sun color** parameter value influence the fog color.
**FogShadowing**
Lets the water surface catch shadows, with adjustable shadow darkness. Valid values run 0–1.
For this to work, the console variable **r_FogShadowsWater** has to be set to 1. **FogShadowing** is only on offer when Lumberyard Editor's **Config Spec** setting is **Very High**.
On top of that, when the **VolFogShadows** property is turned on in the **Terrain\Environment** panel of the **Rollup Bar**, shadow darkness jumps to full automatically. The fog above the water, however, gets volumetric shadowing.
**CapFogAtVolumeDepth**
When false, fog keeps rendering below the river depth you specified.

## Tracking File Access

### Tracking File Access

You can keep tabs on invalid file reads that happen while a game is running. The `Invalid File Access` error fires whenever something tries to read or open files from a thread other than the streaming thread. Operations like these may trigger stalls, and those stalls can be quite severe.

**Note**
Logging covers only access attempts originating from the main thread and the render thread, and the whole feature is turned off in RELEASE builds.

### CVars

Different file-access tracking options are switched on through the console variables below.

**`sys_PakLogInvalidFileAccess`**

`1` (default):
+ Access is logged to `game.log`.
+ Generates a `perfHUD` warning.
+ The warning is displayed in red in the upper left corner of the screen.
+ A 3 second-stall in non-release builds is induced.

**`sys_PakMessageInvalidFileAccess`**
+ On the PC, a popup dialog appears the moment a file is accessed. From there you can break into the debugger or carry on.

### Where invalid access is defined

Which file-access attempts count as invalid is decided by how `ICryPak::DisableRuntimeFileAccess` is implemented to return true or false. You may have to adjust those points differently for single-player versus multiplayer games.

### Exceptions

So that files such as `game.log` can be ignored when tracking file access, create a `CDebugAllowFileAccess` instance within the scope that touches the file.

### Resolving file access callstacks

Any files you gather with `pak_LogInvalidFileAccess 2` still need their callstacks resolved. Doing that calls for the following tools out of the `XenonStackParse` folder in the `Tools` directory:
+ The `.pdb` files from the build
+ The `XenonStackParse` tool
+ The `ProcessFileAccess.py` helper script

To run `ProcessFileAccess.py`, lay out the directory structure like this:

```
<Root>
--> XenonStackParse
--> FileAccessLogs (this folder should contain the .pdb files)
------> Processed (this folder contains the output from XenonStackParse)
```

Launch `ProcessFileAccess.py` from inside the `FileAccessLogs` directory, since `XenonStackParse` looks in the working directory to find the `.pdb` files. The script makes a `Processed` folder and, within it, a file holding the resolved callstack for every one of the log files.

## Image

### Image

Add an **Image** component to an element to give it a color tint or texture.

**To see in-game examples of completed canvases with **Image** components**

1. In Lumberyard Editor, open the UiFeatures level inside the [Samples Project](sample-project-samples.md).

1. Hit **Ctrl+G** to enter play, then go to **Components**, then **Visual Components**, then **Image**.

There you can look at image types such as sliced, stretched, fixed, tiled, stretched to fit, and stretched to fill.

1. Hit **Esc** to leave the game.

To open these same canvases in the **UI Editor**, head to the `lumberyard_version\dev\Gems\LyShineExamples\Assets\UI\Canvases\LyShineExamples\Comp\Image` directory.

The canvases you can open are:
+ `ColorTest.uicanvas`
+ `ImageTypes.uicanvas`

Use the [UI Editor]'s **Properties** pane to set up the following settings for the **Image** component.

**Image Settings**

| Name | Description |
| --- | --- |
| SpriteType | Pick one of the following: [See the AWS documentation website for more details] |
| Sprite path | Hit the browse (**…**) icon to pick a suitable file. Beside **Sprite path**, the open-in (arrow) icon launches the [Sprite Editor](ui-editor-sprite-editor.md). |
| Render target name | Type a render target name and press **Enter**. For more, see [Adding a Render Target to a UI Element](component-render-to-texture.md#adding-render-target-to-UI-element). |
| Index | The sprite sheet image index this component renders. |
| Color | Hit the color swatch to choose another color.  Appears only where the **SpriteType** reads **Sprite/Texture asset** and the image was configured as a sprite sheet through the [Sprite Editor](ui-editor-sprite-editor.md). |
| Alpha | Drag the slider to pick an alpha value from **0** to **1**. |
| Image type | Pick one of the following:  [See the AWS documentation website for more details] |
| Blend Mode | Pick one of the following:  [See the AWS documentation website for more details] |
| Fill Type | Pick one of the following:  [See the AWS documentation website for more details] |
| Fill Amount | How much of the image to fill, from `0.00` to `1.00`. |
| Fill Start Angle | The angle the fill starts at, in degrees clockwise from vertical. |
| Corner Fill Origin | The corner the image starts filling from. Pick one of the following: [See the AWS documentation website for more details] |
| Edge Fill Origin | The edge the image fills about (radial corner) or from (linear). Pick one of the following: [See the AWS documentation website for more details] |
| Fill Clockwise | When ticked, the image fills radially clockwise around the fill center. |
| Fill Center | When ticked, the center segment of a slice-resized sprite stays visible. |
