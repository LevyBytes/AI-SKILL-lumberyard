# River, Simple Motion, Slice Favorites, Snow

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: River; Simple Motion; Slice Favorites; Snow.

## River

### River

****

| --- |
| This is a [preview] feature whose behavior may still change. |

With the **River** component you can cut riverbeds into terrain and fill them with flowing water. To give the impression of moving water, the **River** component relies on 2D materials. It works best for flat rivers that run along level terrain. For rivers that descend a slope, chain several rivers together and break them up with the occasional waterfall.

A **River** depends on the **[Spline](component-spline.md)** component to define its course along the x, y, and z axes. Once a river is placed, its spline points remain editable.

The **River** component is only available once you [enable](gems-system-using-project-configurator.md) the **Roads and Rivers** gem. For more information, see [Enabling Gems](gems-system-using-project-configurator.md).

![[Example animation of the River component.]]

**Topics**
+ [River Properties](#component-river-properties)
+ [Working with the River Component](working-with-the-river-component.md)
+ [River Request Bus Interface](component-river-riverrequestbus-interface-ebus.md)

### River Properties

![[River component properties.]]

The **River** component exposes the properties below.

****

| Name | Description |
| --- | --- |
| Global width | Controls how wide the river is. |
| Per-Vertex Width Modifiers | Adjusts the width at one vertex by adding to or subtracting from the Global width. For more information, see [Modifying the River Width](working-with-the-river-component.md#modifying-river-width). |
| Elements | The points, or vertices, of the river. Each vertex takes either a positive or a negative value. |
| Segment length | The length of an individual segment. Shorter segments raise the polycount that defines the river's curve. Use lower values when you want a river with smooth corners. |
| Tile length | The length of the river's texture. Tune this together with Segment Length so textures don't stretch. |
| Sort priority | A priority you can assign for cases where one river overlaps another. |
| View distance multiplier | How far away the river stays visible. It defaults to 1, and raising it extends the visibility range. |
| Minimum spec | The lowest system configuration level at which the effect shows. Configurations below the chosen value cause the river to disappear. Pick from Low, Medium, High, VeryHigh, and Never.Default value: **Low** |
| Tile width | The width of the river's texture. |
| Depth | How deep the river is. |
| River material | The river's material file. For more information, see [Setting River Material Properties](working-with-the-river-component.md#setting-river-material-properties). |
| Cap at Depth | When selected, fog only renders down to the riverbed. When cleared, fog keeps rendering past the river's specified depth. |
| Density | How thick the fog looks. Larger values produce denser fog. |
| Color | The fog's color. |
| Affected by Sun | When selected, the Sun color value in the [Time of Day Editor](sky-day-sun-params.md) tints the river's fog color. |
| Shadowing | Controls how dark shadows are on the river's surface. Turn on the console variable `r_FogShadowsWater` by setting it to `1` to use this parameter. For more information, see [Using the Console Window](console-intro.md). |
| Caustics - Enabled | Turns on caustics – the light rays the water surface reflects or refracts. |
| Intensity | How strong the normals are while caustics are generated. |
| Height | How far above the water surface the caustics remain visible. |
| Tiling | How the normals tile while caustics are generated. |
| Physics - Enabled | Binds the river to CryPhysics. |
| Speed | How quickly physicalized objects drift along the river. Negative values push objects the other way. |
| Border width | The width of the sloped border along the river's edges. |
| Embankment height | The height of the sloped edges of the river. When the river sits at ground level, give it an embankment height so it reads as flowing. |
| Depth of the river bed | The depth of the trench carved out below the river. |
| River bed width offset | The riverbed's width relative to the river's own width. At 0 the riverbed matches the river width; at -1 it becomes one meter narrower, and so on. |
| Erase width | How far back from the river's edges vegetation gets cleared. Use `0` to clear only the vegetation sitting on the river. Positive values widen the cleared band beyond the river's edge, while negative values leave some vegetation inside the river's borders.  For more information, see [Erasing River Vegetation](working-with-the-river-component.md#erasing-river-vegetation). |
| Erase variance | Adds randomness to vegetation removal so the edge reads more naturally. |

## Simple Motion

### Simple Motion

****

| --- |
| This is a [preview] feature whose behavior may still change. |

The **Simple Motion** component lets you run a motion without involving an animation graph. Attach it to the **[Actor](component-actor.md)** component when a single motion is all your actor needs. When the motion is more involved, turn to the **[AnimGraph](component-animgraph.md)** component instead.

To build cinematics around the **Simple Motion** component, see [Creating Character Animations with the Simple Motion Component](create-cinematics-with-simple-motion-animations-in-track-view-editor.md).

### Simple Motion Component Properties

![[Add the Simple Motion component to an entity to assign a motion for the actor.]]

****

| Property | Description |
| --- | --- |
| **Preview in Editor** | Plays the motion right inside Lumberyard Editor. |
| Motion | Picks the motion you want the actor to perform. |
| Loop motion | Keeps the animation playing without stopping. |
| Retarget motion | Lets a motion authored on an actor with one set of bone lengths play on a different actor whose bone lengths differ. With it on, the motion leaves bone lengths untouched. For it to work, the skeleton has to use the same hierarchy and identical bone names. |
| Reverse motion | Plays the animation backward. |
| Mirror motion | Flips the animation across the character's body parts. For instance, if the actor kicks with the right leg while planting the left, mirroring makes the left leg kick while the right stays planted. |
| Play speed | Sets how fast the motion plays back. |
| **Blend in time** | Sets the motion's blend-in time in seconds. Use it for a motion you want to begin while it blends out of a previous one. |
| **Blend out time** | Sets the motion's blend-out time in seconds. Use it for a motion that is playing now and will blend into the next one. |

## Slice Favorites

### Slice Favorites

Marking a slice as a favorite makes it quicker to reach and to drop into your scenes. Enable the [Slice Favorites](gems-system-gem-slice-favorites.md) gem to use this feature.

Slice favorites are:
+ Saved per user and per project.
+ Instantiated from the viewport or **Entity Outliner**.
+ Flagged as a favorite from the **Asset Browser**.
+ Stored in a directory structure that you can organize and rename to suit your work flow.
+ Shared by importing or exporting.

### Opening the Slice Favorites Panel

Your favorites show up in the **Slice Favorites** panel, where you can rearrange and manage them.

**To open the **Slice Favorites** panel, do one of the following**
+ From the **Entity Outliner**, right-click to bring up the context menu, then choose **Slice favorites**, **Manage favorites**.
![[Right-click to expose the context menu, and then choose Manage favorites.]]
+ Within Lumberyard Editor, choose **Tools**, **Other**, **Slice Favorites**.

The **Slice Favorites** panel opens in its default spot, just above the **Entity Inspector**.
![[The Slice Favorites panel is displayed above the Entity Inspector.]]

### Flagging a Slice as a Favorite

Flag a slice as a favorite to make it appear in the **Slice Favorites** panel.

**To flag a slice as a favorite**
+ From the **Asset Browser**, do one of the following:
+ Right-click a slice and choose **Add as slice favorite**.
+ Drag a slice onto the **Slice Favorites** panel.

### Removing a Slice Favorite

Remove a slice favorite so it no longer shows up in the **Slice Favorites** panel.

**To remove a slice favorite, do one of the following**
+ From the **Asset Browser**, right-click the slice and choose **Remove as slice favorite**.
+ In the **Slice Favorites** panel, right-click the slice, choose **Remove selected**, and confirm the removal in the dialog.

### Managing Slice Favorites

The **Slice Favorites** panel supports a range of management actions.To manage slices in **Slice Favorites**, you can do the following

**Drag and Drop**
Select one or more slices or folders, then drag them into other folders or reorder them within the list.

![[Drag slices and folders in the Slice Favorites panel to rearrange items.]]

**Add a folder**
Right-click the **Slice Favorites** panel and choose **Add folder**.

![[Right-click in the Slice Favorites panel to add a folder.]]

**Rename a folder**
Right-click a folder in the **Slice Favorites** panel and choose **Rename**.

**Rename a slice**
Right-click a slice in the **Slice Favorites** panel and choose **Rename**.
Renaming a slice updates its display name in the **Slice Favorites** panel but leaves the slice's file name unchanged.

**Import favorites from an XML file**
Right-click the **Slice Favorites** panel and choose **Import slice favorites**.

![[Right-click the Slice Favorites panel to import slice favorites.]]

**Export favorites to an XML file**
Right-click the **Slice Favorites** panel, choose **Export slice favorites**, and then pick or create an XML to export to.

### Instantiating a Slice Favorite

**To instantiate a slice favorite, do one of the following:**
+ Right-click the viewport or **Entity Outliner**, choose **Slice favorites**, then browse to the slice you want to instantiate.
![[Right-click in the viewport or Entity Outliner to instantiate a slice favorite.]]
+ Drag a slice out of the **Favorite Slices** panel and into the viewport or the **Entity Outliner**.

## Snow

### Snow

****

| --- |
| This feature is in [preview] release and is subject to change. |

The **Snow** component lets you produce snowfall effects and lay patches of snow and ice across the terrain. A level can hold several **Snow** components on its entities, yet only one is ever in effect — whichever **Snow** component activated most recently wins, and that is the one Lumberyard renders.

Before the **Snow** component will work, the Snow gem has to be enabled. See [Snow Gem](gems-system-gem-snow.md) for further detail.

![[Add the Snow component to your entity to enable snow effects in your level.]]

**Note**
When a level carries both a **Snow** and a **[Rain](component-rain.md)** component, whichever activated last takes priority; running **Snow** and **Rain** at the same time is not possible.

**Contents**
+ [Turning Snow On or Off](#component-snow-enabling-disabling)
+ [Editing Snow Effects](#component-snow-editing)
+ [Snow Component Properties](#component-snow-properties)
+ [EBus Request Bus Interface](#component-snow-ebus-request)
  + [Example Snow Component Request Bus](#snow-ebus-example-script)

### Turning Snow On or Off

Inside Lumberyard Editor, snow is switched on or off by enabling or disabling **AI/Physics**, or by starting and stopping the game.

**To toggle snow effects on or off in Lumberyard Editor**
+ Do one of the following:
  + At the bottom right of the viewport, click **AI/Physics**.
  + Choose **Game**, **Enable Physics/AI**.
  + Press **Ctrl+P**.
  + Press **Ctrl+G** to enter gameplay mode. Press **Esc** to stop the game.

### Editing Snow Effects

Snow effects are editable only while the **AI/Physics** toggle is turned off.

**To edit snow effects**

1. Turn off **AI/Physics**.

1. Adjust the **Snow** component properties.

1. Turn **AI/Physics** back on. Once **AI/Physics** is reenabled, your edits show up in the viewport.

### Snow Component Properties

![[Snow component properties to customize the snow effects in your level.]]

These are the properties of the **Snow** component:

****

| Property | Description |
| --- | --- |
| Enabled | Controls whether snow effects are turned on. Default value: `True` |
| Radius | How far snow reaches across the surface. Default: `50` Valid values: `0` to `1600` |
| Snow Amount | How much snow covers the surface. Default: `10` Valid values: `0` to `100` |
| Frost Amount | How much frost covers the surface. Default: `1` Valid values: `0` to `100` |
| Surface Freezing | How strong the surface freezing effect is. Default: `1` Valid values: `0` to `100` |
| Snowflake Count | How many snowflakes get generated. Default: `100` Valid values: `0` to `10000` |
| Snowflake Size | How large the snowflakes are. Default: `2.5` Valid values: `0` to `100` |
| Brightness | How bright the snowflakes appear. Default: `3` Valid values: `0` to `100` |
| Gravity Scale | The scale put on the gravity acting on the snowflakes. Default: `0.1` Valid values: `0` to `100` |
| Wind Scale | The scale put on the wind acting on the snowflakes. Default: `0.1` Valid values: `0` to `100` |
| Turbulence | The turbulence applied to the snowflakes. Default: `0.1` Valid values: `0` to `100` |
| Turbulence Frequency | The turbulence frequency applied to the snowflakes. Default: `0.1` Valid values: `0` to `100` |

### EBus Request Bus Interface

The request functions below pair with the EBus interface so your game's other components can communicate. This EBus is how you talk to an entity that has a **Snow** component attached. It is reachable during both game time and editing, and you can get at it from C++, Lua, and the **Script Canvas** editor.

When you use them, each individual setter on this bus refreshes the snow simulation right away, which can carry a performance cost if you mean to change several parameters. To sidestep that, set many parameters together with [GetSnowOptions](#get-snow-options) and [SetSnowOptions](#set-snow-options).

For further detail, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| Enable | Turns snow effects on. | None | None | Yes |
| Disable | Turns snow effects off. | None | None | Yes |
| Toggle | Flips whether snow effects are on. | None | None | Yes |
| IsEnabled | Gives back `true` when snow effects are on. | None | Type: Boolean | Yes |
| SetRadius | Sets how far the snow surface reaches. | Type: Float | None | Yes |
| GetRadius | Gives back how far the snow surface reaches. | None | Type: Float | Yes |
| SetSnowAmount | Sets how much snow covers the surface. | Type: Float | None | Yes |
| GetSnowAmount | Gives back how much snow covers the surface. | None | Type: Float | Yes |
| SetFrostAmount | Sets how much frost covers the surface. | Type: Float | None | Yes |
| GetFrostAmount | Gives back how much frost covers the surface. | None | Type: Float | Yes |
| SetSurfaceFreezing | Sets how strong the surface freezing effect is. | Type: Float | None | Yes |
| GetSurfaceFreezing | Gives back how strong the surface freezing effect is. | None | Type: Float | Yes |
| SetSnowFlakeCount | Sets how many snowflakes get created. | Type: `AZ::u32` | None | Yes |
| GetSnowFlakeCount | Gives back how many snowflakes get created. | None | Type: `AZ::u32` | Yes |
| SetSnowFlakeSize | Sets the size of created snowflakes. | Type: Float | None | Yes |
| GetSnowFlakeSize | Gives back the size of created snowflakes. | None | Type: Float | Yes |
| SetSnowFlakeBrightness | Sets how bright the snowflakes are. | Type: Float | None | Yes |
| GetSnowFlakeBrightness | Gives back how bright the snowflakes are. | None | Type: Float | Yes |
| SetSnowFlakeGravityScale | Sets the scale put on the gravity acting on the snowflakes. | Type: Float | None | Yes |
| GetSnowFlakeGravityScale | Gives back the scale put on the gravity acting on the snowflakes. | None | Type: Float | Yes |
| SetSnowFallWindScale | Sets the scale put on the wind acting on the snowflakes. | Type: Float | None | Yes |
| GetSnowFallWindScale | Gives back the scale put on the wind acting on the snowflakes. | None | Type: Float | Yes |
| SetSnowFallTurbulence | Sets the turbulence applied to the snowflakes. | Type: Float | None | Yes |
| GetSnowFallTurbulence | Gives back the turbulence applied to the snowflakes. | None | Type: Float | Yes |
| SetSnowFallTurbulenceFreq | Sets the turbulence frequency applied to the snowflakes. | Type: Float | None | Yes |
| GetSnowFallTurbulenceFreq | Gives back the turbulence frequency applied to the snowflakes. | None | Type: Float | Yes |
| SetSnowOptions | Sets every option for the **Snow** component at once. | SnowOptions | None | Yes |
| GetSnowOptions | Gives back a data structure holding every option for the **Snow** component. | None | SnowOptions | Yes |
| UpdateSnow | Tells Lumberyard to treat this **Snow** component as the basis for snow effects. Whichever **Snow** component is called last takes priority, and Lumberyard uses that one. | None | None | Yes |

### Example Snow Component Request Bus

```
function example:OnActivate()
    SnowComponentRequestBus.Event.SetFrostAmount(self.entityId, 10)
    SnowComponentRequestBus.Event.Toggle(self.entityId)
end
```
