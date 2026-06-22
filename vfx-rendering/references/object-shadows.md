# Object Shadows, Tutorial Using Console Variables To Tune Cascade Shadows, Screenfader Ebuses, Screen Fader

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Object Shadows; Tutorial: Using Console Variables to Tune Cascade Shadows; ScreenFader EBuses; Screen Fader.

## Object Shadows

### Object Shadows

Object shadows let you hand specific objects their own custom shadow maps, which lifts shadow quality thanks to greater world-space shadow texel (texture element) density and a tighter depth range.

The trade-offs are the extra memory those additional shadow maps consume and the higher cost of filtering the shadows.

Only sun shadows are touched by object shadows. To save performance, they aren't sampled on forward geometry — particles, hair, and eyes among them.

### Using I3DEngine

From anywhere in your game code, these I3DEngine interface functions are callable.
+ **AddPerObjectShadow** – Attaches an object shadow.
+ **RemovePerObjectShadow** – Takes an object shadow away.
+ **GetPerObjectShadow** – Fetches the object shadow settings tied to a given `RenderNode`. Leave the `RenderNode` pointer alone; reach for `AddPerObjectShadow\RemovePerObjectShadow` instead.
+ **ShadowMapSize**: The custom shadow map's size, rounded up automatically to the nearest power of two.

### Console Variables

Object shadows can be paired with the **e_ShadowsPerObject** console variable. For that variable, 0 = 0ff, 1 = on, and -1 = don't draw object shadows.

## Tutorial: Using Console Variables to Tune Cascade Shadows

### Tutorial: Using Console Variables to Tune Cascade Shadows

Here you'll see how console variables (CVARs) let you tune the shadows in a scene. The sample used is a 2k island test level built with World Machine.

**Topics**
+ [Prerequisite: Disable Rendering Features](#rendering-graphics-shadows-tuning-disable-rendering-features)
+ [Step 1: Enable Cascade Shadows](#rendering-graphics-shadows-tuning-enable-cascade-shadows)
+ [Step 2: Enable Cascades Debug Mode](#rendering-graphics-shadows-tuning-enable-cascades-debug-mode)
+ [Step 3: Maximize the Number of Cascades](#rendering-graphics-shadows-tuning-maximize-the-number-of-cascades)
+ [Step 4: Change the Size of the Root Cascade](#rendering-graphics-shadows-tuning-change-the-size-of-the-root-cascade)
+ [Step 5: Change the Step Size](#rendering-graphics-shadows-tuning-change-the-step-size)
+ [Step 6: Enable Shadows Debug Mode](#rendering-graphics-shadows-tuning-enable-shadows-debug-mode)

### Prerequisite: Disable Rendering Features

Start by switching off rendering features such as fog, since they can hide distant shadows from view. Turn fog off with this command:

```
e_Fog=0
```

### Step 1: Enable Cascade Shadows

Out of the box, terrain has its shadow cascades turned off, as the image below shows.

![[Shadow cascades disabled.]]

Switch cascade shadows on for terrain with this command:

```
e_GsmCastFromTerrain=1
```

Shadows now fall on the left side of the cliff in the foreground.

![[Shadow cascades enabled.]]

Set `e_GsmCastFromTerrain` back to `0` to turn cascade shadows off.

```
e_GsmCastFromTerrain=0
```

### Step 2: Enable Cascades Debug Mode

Debug mode helps you make out the cascades and watch how the shadow-related console variables behave. Switch debug mode on with this command:

```
e_ShadowsCascadesDebug=1
```

Under debug mode, every cascade gets its own color. Below, red marks the closest cascade and pink the most distant.

```
Cascade 0: Red
Cascade 1: Green
Cascade 2: Blue
Cascade 3: Yellow
Cascade 4: Pink
```

The viewport shows this, as the next image makes clear. Anywhere lacking these special colorings has no shadows.

![[Cascades debug mode enabled.]]

### Step 3: Maximize the Number of Cascades

For the best-looking shadows, push the cascade count to its maximum first, then trim back as needed. To maximize them, set the `e_GsmLodsNum` console variable, which fixes how many gradient shadow map levels of detail (LOD) exist. Its default is `5`.

**Note**
That `5` default holds even with the `sys_spec_shadows` group console variable cranked to its top value (`8`).

Bump the cascade count up to 7 with this command:

```
e_GsmLodsNum=7
```

For the example, that command widens the debug cascade color set to the following:

```
Cascade 0: Red
Cascade 1: Green
Cascade 2: Blue
Cascade 3: Yellow
Cascade 4: Pink
Cascade 5: Light Blue
Cascade 6: Red Orange
```

**Note**
The extra cascade numbers and their colors aren't shown in the viewport's upper left, but they do show up on the terrain.

That light blue color reveals the shadow range now reaches much farther into the distance.

![[Increasing the number of cascades.]]

### Step 4: Change the Size of the Root Cascade

Within a scene, terrain steps away from root cascade 0 up front toward the higher-numbered cascades in back. Give root cascade 0 its size in meters with the `e_GsmRange` console variable. The examples here demonstrate how different `e_GsmRange` values shape the shadows.

The first example puts `e_GsmRange` at `0.5`.

```
e_GsmRange=0.5
```

In the resulting image, Cascade 0 (red) hasn't appeared yet. Cascades 1 through 6 (green, blue, yellow, pink, light blue, and red-orange) come into view one after another as you look deeper into the distance. Past the final cascade, the mountain keeps its usual brownish color.

![[Root cascade set to 0.5.]]

The command below widens the root cascade's range to 1 meter.

```
e_GsmRange=1.0
```

At this value, Cascade 0 shows up in red in the foreground. The range has stretched to take in the far mountain under Cascade 6 (red-orange).

![[Root cascade set to 1 meter.]]

This next command resets the root cascade's range to 3 meters, the default.

```
e_GsmRange=3.0
```

In the example, that setting grows the area of the red Cascade 0 up front, shoving the other cascades farther back. The distant mountain that was Cascade 6 (red-orange) is now Cascade 5 (light blue), and Cascade 6 has dropped out of view.

![[Root cascade set to the default of 3 meters.]]

From here, you can drop the cascade count from 7 down to 6 with this command.

```
e_GsmLodsNum=6
```

As the following image demonstrates, this command leaves the shadow range visually unchanged.

![[Number of cascades set to 6.]]

### Step 5: Change the Step Size

How much each successive cascade shifts is set by the range step size. The command below uses a range of 3, the default.

```
e_GsmRangeStep=3
```

This command drops the range to 1.5.

```
e_GsmRangeStep=1.5
```

The image below shows how sharply that cuts the range. Here the cascade count remains 6 (`e_GsmLodsNum=6`) and the root cascade stays at 3 meters (`e_GsmRange=3.0`). Even so, the far mountains lose their shadows.

![[Range step size set to 1.5.]]

Keeping those settings, the next example moves the range step to 2.7.

```
e_GsmRangeStep=2.7
```

This stretches the cascades back out so they stop just shy of the most distant mountain.

![[Range step size set to 2.7.]]

The next example trims the cascade count from 6 to 5 while raising the range step to 3.5.

```
e_GsmLodsNum=5
e_GsmRange=3.0
e_GsmRangeStep=3.5
```

Thanks to the larger range step, those fewer cascades blanket roughly the same stretch of terrain as before. What used to be Cascade 5 (light blue) is now Cascade 4 (pink).

![[Fewer cascades with a greater range step.]]

### Step 6: Enable Shadows Debug Mode

Where the `e_ShadowsCascadesDebug` console variable came earlier, the `e_ShadowsDebug` debug mode instead lays out per-cascade information across individual windows in the viewport. Turn shadows debug mode on with this command:

```
e_ShadowsDebug=1
```

Below, the image shows the viewport once shadows debug mode is on.

![[Shadows debug mode enabled]]

This next shadows-debug-mode example keeps the full set of 7 cascades but reins in their reach by setting the range step to 2.25.

```
e_ShadowsDebug=1
e_GsmLodsNum=7
e_GsmRange=3.0
e_GsmRangeStep=2.25
```

![[Shadows debug mode with 7 cascades and a range step of 2.25.]]

## ScreenFader EBuses

### ScreenFader EBuses

Supplies the Lua scripting counterpart to the **[Screen Fader](screen-fader-node.md)** node found in **Script Canvas**.

For more about working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

**Contents**
+ [ScreenFaderRequestBus FadeOut](#screen-fader-request-bus-fade-out)
+ [ScreenFaderRequestBus FadeIn](#screen-fader-request-bus-fade-in)
+ [ScreenFaderRequestBus SetTexture](#screen-fader-request-bus-set-texture)
+ [ScreenFaderRequestBus SetScreenCoordinates](#screen-fader-request-bus-set-screen-coordinates)
+ [ScreenFaderRequestBus GetCurrentColor](#screen-fader-request-bus-get-current-color)
+ [ScreenFaderNotificationBus OnFadeOutComplete](#screen-fader-notification-bus-on-fade-out-complete)
+ [ScreenFaderNotificationBus OnFadeInComplete](#screen-fader-notification-bus-on-fade-in-complete)
+ [ScreenFaderManagementRequestBus GetNumFaderIDs](#screen-fader-management-request-bus-get-num-fader-ids)

### ScreenFaderRequestBus FadeOut

Kicks off a fade out toward a solid color.

****

| Parameter | Type | Description |
| --- | --- | --- |
| color | Color | The color to fade out to. How the **Color** property gets used hinges on the **Use Current Color** value and on whether the transition is a fade in or fade out. |
| duration | Float | Length of the fade out, in seconds. |
| useCurrentColor | Boolean | Set true and the fade overlay carries on from the current color; set false and it opens fully transparent.**Current Color** is the color the fader renders, alpha channel included, and is usually whatever color was left behind by earlier fading. The [Color Property Behavior](screen-fader-node.md#color-property-behavior) table lists the color values that blend to form the fading transition. |
| updateAlways | Boolean | Keeps fading going even while the game is paused. |

### ScreenFaderRequestBus FadeIn

Kicks off a fade in toward a solid color.

****

| Parameter | Type | Description |
| --- | --- | --- |
| color | Color | The color to fade through. Disregarded when **Use Current Color** is true. |
| duration | Float | Length of the fade, in seconds. |
| useCurrentColor | Boolean | Set true and the fade overlay carries on from the current color; set false and it opens from the target color. |
| updateAlways | Boolean | Keeps fading going even while the game is paused. |

### ScreenFaderRequestBus SetTexture

Assigns a texture to the fade overlay.

****

| Parameter | Type | Description |
| --- | --- | --- |
| textureName | String | The name of a texture to fade from or to. Pass an empty string to clear the texture. For more, see [Finding the Texture Name](finding-texture-by-names.md). |

### ScreenFaderRequestBus SetScreenCoordinates

Sets where on screen the fade overlay gets drawn.

****

| Parameter | Type | Description |
| --- | --- | --- |
| screenCoordinates | Vector4 | Sets the screen coordinates (left, top, right, and bottom) where the fade overlay is drawn.  Full screen (`0`, `0`, `1`, `1`) is the default. |

### ScreenFaderRequestBus GetCurrentColor

Hands back the fade overlay's current color.

### ScreenFaderNotificationBus OnFadeOutComplete

A callback function invoked once fading out has finished.

### ScreenFaderNotificationBus OnFadeInComplete

A callback function invoked once fading in has finished.

### ScreenFaderManagementRequestBus GetNumFaderIDs

Hands back how many fader IDs are available. That count isn't necessarily the number of faders that have been created.

## Screen Fader

### Screen Fader

Drives fading the screen to a color, a texture, or both. You might reach for this node to script cinematic transitions — fading to black or fading to a loading-screen texture, say. The fade itself is a screen overlay drawn over the top of the scene, and you can resize and reposition that overlay to something smaller than full screen, which comes in handy for laying letter boxes across the top and bottom of the screen. Pair custom positioning with a texture and this node becomes a fast way to frame the picture with decorative borders.

To work with the **Screen Fader** node from the Track View, see [Screen Fader Node](cinematics-track-view-nodes-screen-fader.md).

**Topics**
+ [Inputs](#screen-fader-input)
+ [Outputs](#screen-fader-output)
+ [ScreenFader EBuses](screen-fader-ebuses.md)

![[screenfader, screenfadernode]]

**Example**
In the script below, the screen fades in, then out, and then in once more.

![[Use the Screen Fader node to fade the screen in and out to black.]]

**Example**
Watch the following screen fading during a game.

![[Use the Screen Fader node to fade the screen.]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Fade Out | Event | Kicks off a fade out toward a color or texture. |
| Fade In | Event | Kicks off a fade back in from a color or texture. |
| Fader Id | Number | Names which fader to use, so you can keep separate settings and/or stack fades on top of one another. |
| Fade In Time | Number | How many seconds the fade in takes. |
| Fade Out Time | Number | How many seconds the fade out takes. |
| Color | Color | The color to fade to and from; the alpha channel is disregarded.How this property gets used hinges on the Use Current Color value and on whether the transition is a fade in or fade out. |
| Use Current Color | Boolean | Set true to keep using the current color for the fade overlay. How the **Color** property gets used hinges on the **Use Current Color** value and on whether the transition is a fade in or fade out. **Current Color** is the color the fader renders, alpha channel included, and is usually whatever color was left behind by earlier fading. The [Color Property Behavior](#color-property-behavior) table in the next section lists the color values that blend to form the fading transition. |
| Texture Name | String | (Optional) The name of a texture to fade from or to. Leave this empty to fade with solid colors only.  For more, see [Finding the Texture Name](finding-texture-by-names.md). |
| Update Always | Boolean | Keeps fading going even while the game is paused. |
| Screen Coordinates | Vector4 | Sets the screen coordinates (left, top, right, and bottom) where the fade overlay is drawn. Full screen (`0`, `0`, `1`, `1`) is the default. |

### Color Property Behavior

The actual color values that blend to produce the fading transition are shown in the table below.
+ **Fading** – Whether a fade-in or fade-out effect was set off.
+ **Use Current Color** – The node's **Use Current Color** input setting.
+ **Start Color** – The color used to render the overlay as the transition begins.
+ **Final Color** – The color used as the transition ends.
+ **Color** – The node's **Color** input setting.
+ **Current Color** – The color the fader actively renders, alpha channel included, which is usually whatever color was left behind by earlier fading.

| Fading | Use Current Color Input | Start Color | Final Color |
| --- | --- | --- | --- |
| In | true | **Current Color** | Current Color with Alpha=0 |
| In | false | **Color** input with Alpha=1 | Color input with Alpha=0 |
| Out | true | **Current Color** | Current Color with Alpha=1 |
| Out | false | **Color** input with Alpha=0 | Color input with Alpha=1 |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Fade Out Complete | Event | Sent once the fade out finishes. |
| Fade In Complete | Event | Sent once the fade in finishes. |
| Current Color | Color | Puts out the current value of the fade overlay color. |

**Note**
Most **Script Canvas** graphics features carry over to Lua. **ScreenFader**, however, exists as a single node in **Script Canvas** but as an EBus in Lua. For more, see [ScreenFader EBuses](screen-fader-ebuses.md).
