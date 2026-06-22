# Time Of Day Parameters, Creating Rivers, Applying A River Material, Creating Roads ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Time of Day Parameters; Creating Rivers; Applying a River Material; Creating Roads; Applying a Road Material; Adding a Terrain Texture Layer; Importing Terrain Texture Layers; Using Terrain Texture Layers; Applying a Texture Layer Material.

## Time of Day Parameters

### Time of Day Parameters

Configure the parameters below to dial in your sun, fog, and shadow settings.

**Topics**
+ [Sun Parameters](#sun-time-of-day-parameters)
+ [Fog Parameters](#fog-time-of-day-parameters)
+ [Volumetric Fog Parameters](#volumetric-fog-time-of-day-parameters)
+ [Sky Light Parameters](#sky-light-time-of-day-parameters)
+ [Night Sky Parameters](#night-sky-time-of-day-parameters)
+ [Night Sky Multiplier Parameters](#night-sky-multiplier-time-of-day-parameters)
+ [Cloud Shading Parameters](#cloud-shading-time-of-day-parameters)
+ [Sun Ray Effects Parameters](#sun-ray-effects-time-of-day-parameters)
+ [Advanced Parameters](#advanced-time-of-day-parameters)
+ [Filters Parameters](#filters-time-of-day-parameters)
+ [Depth of Field Parameters](#depth-of-field-time-of-day-parameters)
+ [Shadows Parameters](#shadows-time-of-day-parameters)

### Sun Parameters

****

| Sun | Type | Value | Description |
| --- | --- | --- | --- |
| Sun color | R,G,B | 0 to 254 | Sets the sun's color via RGB values. Pair it with **Sun intensity** to land on the scene luminance you want. It likewise governs the color and intensity of the moon's light. |
| Sun intensity (lux) | float | 0.00 to 550000.00 | Sets how bright the sun is. The value is multiplied against the sun color to produce the final color. |
| Sun specular multiplier | float | 0.0 to 4.0 | Governs how bright and intense the sun appears on specular materials throughout your scene. |

### Fog Parameters

****

| Fog | Type | Value | Description |
| --- | --- | --- | --- |
| Color (bottom) | R,G,B | 0 to 254 | Sets the bottom fog color. |
| Color (bottom) multiplier | float | 0.0 to 16.0 | Sets how intense the bottom fog color is. The value is multiplied against the top fog color to fix the brightness of the bottom one.  Try `3` for midday and three timeline keys holding `0.02`; this yields a localized orange bloom that follows the sun down. |
| Height (bottom) | float | -5000 to 30000 | Anchors the vertical fog gradient at a reference height — the level where the fog color hits the chosen top color.  Where density is concerned, it's the level where the vertical density falloff reaches the chosen density. |
| Density (bottom) | float | 0.0 to 1.0 | Sets the fog density at the bottom. Anything above 0 and below 1 makes the fog taper off gradually. |
| Color (top) | R,G,B | 0 to 254 | Sets the color of the fog component responsible for halos around the sun and scattered sunlight. |
| Color (top) multiplier | float | 0.0 to 16.0 | Sets how intense the top fog color is. The value is multiplied against the bottom fog color to fix the brightness of the top one. |
| Height (top) | float | -5000 to 30000 | Anchors the vertical fog gradient at its reference height. For color, it's the level where the chosen color reaches at the top. Where density applies, it's the level where the vertical density falloff reaches the chosen density. |
| Density (top) | float | 0.0 to 1.0 | Sets the fog density at the top. Push the top density above the bottom density to invert the vertical falloff, giving thick fog overhead and clear views below; you can also match the two. Volumetric fog math treats a level as one continuous, unbounded volume. A density above 0 at the chosen top height won't make the fog cut off abruptly there — it keeps tapering off. The same holds for a bottom boundary or for density values under 1. |
| Color height offset | float | -1.0 to 1.0 | Nudges where, in height, the vertical gradient sits between its top and bottom fog colors. |
| Color (radial) | R,G,B | 0 to 254 | Sets the color of the fog component responsible for halos around the sun and scattered sunlight. |
| Color (radial) multiplier | float | 0.0 to 16.0 | Sets the multiplier on that fog color component. Radial fog stands out more as light intensity drops, so you can ease the multiplier down toward the end of the timeline. It also reaches the moon at night, so two timeline keys set to `0` work well. |
| Radial size | float | 0.0 to 1.0 | Sets the radial fog glow's size (the bloom around the sun) perpendicular to the camera. It can also strengthen effects such as the colors ringing the sun at sunrise or sunset. |
| Radial lobe | float | 0.0 to 1.0 | Sets the radial fog glow's size toward the camera, or how strongly distance affects the radial fog. Larger values make the scene foggier.  Smaller values touch only the horizon. |
| Final density clamp | float | 0.0 to 1.0 | Caps the maximum density the fog can reach, keeping the sky, horizon, and other bright, distant objects visible through heavy fog.  Set it too low and depth perception suffers, producing unconvincing visuals and visible artifacts, particularly while moving the camera. |
| Global density | float | 0.0 to 100.0 | Sets the global fog density. Larger values make the fog denser. |
| Ramp start | float | 0.0 to 30000.0 | Sets the distance from the camera where the fog begins rendering at `0` density.  Use it to clear fog near the camera and fade it in at a chosen distance. |
| Ramp end | float | 0.0 to 30000.0 | Sets the distance from the camera where the fog stops rendering at `0` density.  Use it to clear fog near the camera and fade it out at a chosen distance. |
| Ramp influence | float | 0.0 to 1.0 | Sets how strongly the ramp values shape the fog's rendering. |
| Shadow darkening | float | 0.0 to 1.0 | Governs how the fog looks in shadowed areas. It sets how much the fog color darkens per pixel based on that pixel's volumetric shadow value.  This applies after the darkened fog color is computed from the sun and ambient darkening factors. See the next two parameters. |
| Shadow darkening sun | float | 0.0 to 1.0 | Sets how strongly the sun shapes the radial fog color. |
| Shadow darkening ambient | float | 0.0 to 1.0 | Sets how strongly the surroundings drive the height gradient of the ambient fog color. |
| Shadow range | float | 0.0 to 1.0 | Sets how far volumetric shadows render, up to 10% (0.1) of the level's clipping plane distance.  Smaller values are more accurate but don't push the shadows out as far as larger ones. |

### Volumetric Fog Parameters

****

| Volumetric fog | Type | Value | Description |
| --- | --- | --- | --- |
| Height (bottom) | float | -5000.0 to 30000.0 | Anchors the vertical fog gradient at a reference height — the level where the fog color hits the chosen top color.  Where density is concerned, it's the level where the vertical density falloff reaches the chosen density. |
| Density (bottom) | float | 0.0 to 1.0 | Sets the fog density at the bottom. Anything above `0` and below `1` makes the fog taper off gradually. |
| Height (top) | float | -5000.0 to 30000.0 | Anchors the vertical fog gradient at its reference height. For color, it's the level where the chosen color reaches the top.  Where density applies, it's the level where the vertical density falloff reaches the chosen density. |
| Density (top) | float | 0.0 to 1.0 | Sets the fog density at the top. Push the top density above the bottom density to invert the vertical falloff, giving thick fog overhead and clear views below; you can also match the two. Volumetric fog math treats a level as one continuous, unbounded volume.  A density above `0` at the chosen top height won't make the fog cut off abruptly there — it keeps tapering off. The same holds for a bottom boundary or for density values under `1`. |
| Global density | float | 0.0 to 100.0 | Sets the global volumetric fog density. Larger values make the fog denser. |
| Ramp start | float | 0.0 to 30000.0 | Sets the distance from the camera where the fog begins rendering at `0` density. |
| Ramp end | float | 0.0 to 30000.0 | Sets the distance from the camera where the fog stops rendering at `0` density. |
| Color (atmosphere) | R,G,B | 0 to 254 | Sets the fog color for the atmosphere.  As examples, try light blue (`140`, `230`, `255`) for midday, a darker blue (`90`, `148`, `164`) for sunset or sunrise, and white for night. |
| Anisotropy (atmosphere) | float | -1.0 to 1.0 | Tunes the anisotropy of sun atmosphere scattering.  Valid values: `-1` to `1`. Below `0`, the fog shifts opposite the sun. Above `0`, atmospheric fog looks consistent. |
| Color (sun radial) | R,G,B | 0 to 254 | Sets the color of the glow ringing the sun. |
| Anisotropy (sun radial) | float | -1.0 to 1.0 | Tunes the anisotropy of sun radial scattering. Below `0`, the glow shifts to the side opposite the sun. Above `0`, the radial color stays visible even when you look away from the sun. |
| Radial blend factor | float | 0.0 to 1.0 | Mixes the sun radial color into the atmosphere color.  Valid values: 0 to 1.  Use 0 to switch radial fog off. |
| Radial blend mode | float | 0.0 to 1.0 | Tunes the blend mode between atmosphere fog and radial fog.  Use `0` for additive blending.  Use `1` for linear interpolation. |
| Color (entities) | R,G,B | 0 to 254 | Sets the global fog color for volumetric lights other than the sun. |
| Anisotropy (entities) | float | -1.0 to 1.0 | Tunes how volumetric fog entities look depending on the viewing angle relative to the sun. 0 = isotropic 1 = perfect forward -1 = perfect backward in-scattering. |
| Range | float | 0.0 to 8192.0 | Tunes the maximum radius of volumetric fog.  Defaults to `64`. |
| In-scattering | float | 0.0 to 100.0 | Sets how much light (the sun included) the fog scatters. Larger values make the scene foggier (density itself stays the same) with bigger, brighter glow. |
| Extinction | float | 0.0 to 100.0 | Sets how much light the fog soaks up. Larger values produce a thick, atmospheric effect that sunlight struggles to break through. |
| Analytical fog visibility | float | 0.0 to 1.0 | Tunes the global visibility of analytical fog. Use `0` to hide analytical volumetric fog. Use `1` to show it. |
| Final density clamp | float | 0.0 to 1.0 | Caps the maximum density the fog can reach, keeping the sky, horizon, and other bright, distant objects visible through heavy fog.  Set it too low and depth perception suffers, producing unconvincing visuals and visible artifacts, particularly while moving the camera. |

### Sky Light Parameters

****

| Sky Light | Type | Value | Description |
| --- | --- | --- | --- |
| Sun intensity | R,G,B | 0 to 254 | Sets the sun's illuminance and uses an RGB sun color value to derive the atmosphere color. Pair it with Sun color to reach the scene luminance you want. Bright sunlight averages around 120000 lux. Since the sun dims as it nears the horizon, add timeline keys to drop the intensity to suit.  For accurate night-time shadows, add timeline keys and set the value to `5`. |
| Sun intensity multiplier | float | 0.0 to 1000.0 | Sets how bright the sun is. The brightness is multiplied against the sun intensity to produce the final color. Pair it with Sun color multiplier to reach the scene luminance you want.  Larger values brighten the sky; smaller values fake an eclipse. |
| Mie scattering | float | 0.0 to 1000.0 | Tunes mie scattering — the kind caused by pollen, dust, smoke, water droplets, and similar particles low in the atmosphere. It happens when those scattering particles are larger than the radiation wavelengths hitting them, and it's why clouds look white.  Larger values haze the sky; smaller values clear it. `4.8` gives a balanced sky. |
| Rayleigh scattering | float | 0.0 to 1000.0 | Tunes rayleigh scattering — sunlight scattering off atmospheric gases. It happens when those scattering particles are smaller than the radiation wavelengths hitting them.  Shorter wavelengths scatter more, which is why the sky reads blue.  Larger values push the sky red-yellow; smaller values push it blue. The default `2.0` yields a blue daytime sky and a red-yellow sunset. |
| Sun anisotropy factor | float | -0.9999 to 0.9999 | Tunes the sun's apparent size. As the value nears -`1.0`, the sun's disk sharpens and shrinks. Larger values give a bigger, fuzzier disk.  `-0.995` gives a balanced size. |
| Wavelength (R) | float | 380.0 to 780.0 | Sets the atmosphere's hue via RGB values. Adjusting the color values and gradients lets you build distinct atmospheres. This pairs especially well with rayleigh scattering when the sun intensity is pure, bright white. |
| Wavelength (G) | float | 380.0 to 780.0 | Sets the atmosphere's hue via RGB values. Adjusting the color values and gradients lets you build distinct atmospheres. This pairs especially well with rayleigh scattering when the sun intensity is pure, bright white. |
| Wavelength (B) | float | 380.0 to 780.0 | Sets the atmosphere's hue via RGB values. Adjusting the color values and gradients lets you build distinct atmospheres. This pairs especially well with rayleigh scattering when the sun intensity is pure, bright white. |

### Night Sky Parameters

****

| Night Sky | Type | Value | Description |
| --- | --- | --- | --- |
| Horizon color | R,G,B | 0 to 254 | Sets the horizon color of the night sky gradient, with the RGB value scaled by the multiplier.  A dark blue (`20`, `36`, `51`) makes a light pollution effect read more strongly. |
| Zenith color | R,G,B | 0 to 254 | Sets the zenith color of the night sky gradient, with the RGB value scaled by the multiplier. Set it to black to have the night sky darken steadily as it climbs from the horizon. |
| Zenith shift | float | 0.0 to 16.0 | Sets where the two night-sky-gradient colors transition. Smaller values pull the transition toward the bottom.  Larger values pull it toward the top. `0.8` gives a smooth transition. |
| Star intensity | float | 0.0 to 16.0 | Sets the overall star brightness. The stars flicker by design and can't be controlled. To brighten them at night, set this to `0.01` between 00:00 – 06:00 and 18:00 – 23:59. |
| Moon color | R,G,B | 0 to 254 | Sets the moon's emissive color, with the RGB value scaled by the multiplier. For a less saturated blue moon, use 51, 58, 65. For a light blue transition color, place two keys at 07:00 and 17:00 set to `200`, `228`, `255`. Setting it to `0` drops the moon texture. |
| Moon inner corona color | R,G,B | 0 to 254 | Sets the color of the moon's inner corona (the glow around the moon), with the RGB value scaled by the multiplier. |
| Moon inner corona scale | float | 0.0 to 2.0 | Sets the size and blur of the moon's inner corona. Smaller values give a larger, blurrier corona; larger values give a smaller, sharper one. |
| Moon outer corona color | R,G,B | 0 to 254 | Sets the color of the moon's outer corona, with the RGB value scaled by the multiplier. |
| Moon outer corona scale | float | 0.0 to 2.0 | Sets the size and blur of the moon's outer corona. Smaller values give a larger, blurrier corona; larger values give a smaller, sharper one. |

### Night Sky Multiplier Parameters

****

| Night Sky Multiplier | Type | Value | Description |
| --- | --- | --- | --- |
| Horizon color | float | 0.0 to 1.0 | Sets the multiplier for the Night Sky's **Horizon color**. |
| Zenith color | float | 0.0 to 1.0 | Sets the multiplier for the Night Sky's **Zenith color**. |
| Moon color | float | 0.0 to 1.0 | Sets the multiplier for the Night Sky's **Moon color**. |
| Moon inner corona color | float | 0.0 to 1.0 | Sets the multiplier for the Night Sky's **Moon inner corona color**. |
| Moon outer corona color | float | 0.0 to 1.0 | Sets the multiplier for the Night Sky's **Moon outer corona color**. |

### Cloud Shading Parameters

****

| Cloud Shading | Type | Value | Description |
| --- | --- | --- | --- |
| Sun contribution | float | 0.0 to 16.0 | Sets how much the sun drives cloud brightness. |
| Sun custom color | R,G,B | 0 to 254 | Sets the RGB sun color. |
| Sun custom color multiplier | float | 0.0 to 16.0 | Sets the sun's brightness, multiplied against the sun custom color. |
| Sun custom color influence | float | 0.0 to 1.0 | Sets how strongly the sun's color feeds into the cloud color. |

### Sun Ray Effects Parameters

****

| Sun Ray Effects | Type | Value | Description |
| --- | --- | --- | --- |
| Sun shafts visibility | float | 0.0 to 1.0 | Sets how visible the sun shafts are. Larger values emphasize the shadow streaks formed as sunlight cuts past objects. |
| Sun rays visibility | float | 0.0 to 10.0 | Sets how visible the sun rays are. Larger values brighten the rays around the sun. |
| Sun rays attenuation | float | 0.0 to 10.0 | Controls how long the rays cast by the sun extend. Larger values shorten the rays around the sun. |
| Sun rays suncolor influence | float | 0.0 to 1.0 | Sets how strongly the sun's color feeds into the sun rays' color.  Use `1` to take the sun rays' color straight from the sun.  Use `0` to take it from a custom color.  Use anything between `0` and `1` to blend the sun color with the custom color. |
| Sun rays custom color | R,G,B | 0 to 254 | Sets a custom color for the sun rays. To apply it, raise the **Sun rays sun color influence** parameter above `0`. |

### Advanced Parameters

****

| Advanced | Type | Value | Description |
| --- | --- | --- | --- |
| **Skybox multiplier** | float | 0.0 to 1.0 | Sets the brightness of a static skybox. Has no effect on a dynamic sky. |

### Filters Parameters

****

| Filters | Type | Value | Description |
| --- | --- | --- | --- |
| Grain | float | 0.0 to 8.0 | Sets the strength of the grain filter laid over the final image. |
| Photofilter color | R,G,B | 0 to 254 | Sets the RGB of the color filter laid over the final image. |
| Photofilter density | float | 0.0 to 1.0 | Sets the strength of the color filter laid over the final image. |

### Depth of Field Parameters

****

| Depth of Field | Type | Value | Description |
| --- | --- | --- | --- |
| Focus range | float | 0.0 to 10000 | Sets the distance at which the background begins to soften and blur. |
| Blur amount | float | 0.0 to 1.0 | Sets how strong the blur is in out-of-focus areas. |

### Shadows Parameters

****

| Shadows | Type | Value | Description |
| --- | --- | --- | --- |
| Cascade N: Bias | float | 0.0 to 10.0 | Sets the offset distance separating the shadow cascade from whatever object casts the shadow. Realism-wise, a value somewhere between `0.01` and `0.05` works well. |
| Cascade N: Slope Bias | float | 0.0 to 500.0 | Tunes the gradient (slope-based) bias used to compute the shadow bias. Larger values cut down shadows cast by an object at a high light angle. For a more realistic look, keep the value between `32` and `64`. Slope bias barely affects performance. |
| Shadow jittering | float | 0.0 to 10.0 | Sets shadow sharpness. Larger values may cost performance. |

## Creating Rivers

### Creating Rivers

For your environment level, you can give the terrain believable rivers, waterfalls included.

Keep the following best practices and guidelines in mind as you build rivers.
+ Because rivers are 2D objects, they can't be made to run down steep slopes. To get a river flowing down a gentle slope, though, you can tilt it slightly along the z-axis (Z=0.5 to 1.0).
+ For rivers that look like they tumble down steep slopes, build several rivers and join them with waterfalls.
+ Placing more points along the river geometry gives you finer control over its direction and curvature.
+ The wider a river is, the further apart its points should sit to keep sharp corners from clipping.
+ For extra realism, paint a different texture along the river bottom and add vegetation.
+ For extra realism, layer in particle effects.

For details on the river entity, see [River Entity].

**Topics**
+ [Preparing the River Terrain](terrain-rivers-prep-terrain.md)
+ [Creating the River Entity](terrain-rivers-entity.md)
+ [Applying a River Material](terrain-rivers-material.md)
+ [Adjusting River Spline Geometry](terrain-rivers-spline-geometry.md)
+ [Splitting and Merging Rivers](terrain-rivers-split-merge.md)

## Applying a River Material

### Applying a River Material

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

With the river entity in place, you can give the river a material. Rivers rely on the [WaterVolume Shader](shader-ref-watervolume.md).

**To apply a material to a river**

1. On the **Objects** tab of the **Rollup Bar**, choose **Misc**, **River**.

1. Choose **<No Custom Material>** to bring up Material Editor.

1. Within the Material Editor, open the tree and pick your asset.

1. Adjust the material settings and [WaterVolume Shader](shader-ref-watervolume.md) parameters as needed.

1. When you're done, choose **Assign Item to Selected Objects**, and shut Material Editor.

## Creating Roads

### Creating Roads

For your environment level, you can give the terrain believable roads.

For details on the road entity, see [Road Entity].

**Topics**
+ [Creating the Road Entity](terrain-roads-entity.md)
+ [Applying a Road Material](terrain-roads-material.md)
+ [Adjusting Road Spline Geometry](terrain-roads-spline-geometry.md)
+ [Splitting and Merging Roads](terrain-roads-split-merge.md)

## Applying a Road Material

### Applying a Road Material

Legacy notice: The tools and features covered here are [legacy]. To work with legacy tools inside Lumberyard Editor, turn off the [CryEntity Removal gem] through the [Project Configurator] or from the [command line]. Further detail on legacy functionality is available in the [Lumberyard Legacy Reference].

Once the Road entity sits in place, you can give the road a material.

**To apply a material to a road**

1. On the **Objects** tab of the **Rollup Bar**, choose **Misc**, **Road**.

1. Choose **<No Custom Material>** to bring up the Material Editor.

1. Within the Material Editor, open the tree and pick your asset.

1. Adjust the material settings and shader parameters as needed.

1. When you're done, choose **Assign Item to Selected Objects**, and shut the Material Editor.

## Adding a Terrain Texture Layer

### Adding a Terrain Texture Layer

Make a fresh texture layer, then swap the terrain texture and material however you like.

**To add a terrain texture layer**

1. From Lumberyard Editor, pick **Tools**, **Other**, **Terrain Texture Layers**.

1. In **Terrain Texture Layers**, under **Layer Tasks**, choose **Add Layer**.

1. Double-click the **NewLayer** text and give it a unique name.

1. Choose **Materials/material_terrain_default** to bring up Material Editor.

1. In the tree, choose **Materials\material_terrain_default** and tweak the material and other settings as needed.

## Importing Terrain Texture Layers

### Importing Terrain Texture Layers

Bringing in a saved layer applies all of its materials, textures, and shader settings to your level in one quick step.

**To import a terrain texture layer**

1. From Lumberyard Editor, pick **Tools**, **Other**, **Terrain Texture Layers**.

1. Choose **File**, **Import Layers**.

1. Pick the layer (`.lay`) file you want to bring in, then choose **Open**.

## Using Terrain Texture Layers

### Using Terrain Texture Layers

To dress up your environment level, you can build terrain texture layers and paint with them.

The go-to tool for making and managing your level's terrain texture layers is the Terrain Texture Layers editor.

**For information about working with splat maps, see [Importing Splat Maps](terrain-splat-maps.md).**
+ [Adding a Terrain Texture Layer](terrain-texture-layers-add.md)
+ [Applying a Texture Layer Material](terrain-texture-layers-material.md)
+ [Importing Terrain Texture Layers](terrain-texture-layers-import.md)
+ [Exporting Terrain Texture Layers](terrain-texture-layers-export.md)
+ [Painting Terrain Texture Layers](terrain-texture-layers-paint.md)
+ [Changing Terrain Tile Resolution](terrain-texture-tiles-resolution.md)

## Applying a Texture Layer Material

### Applying a Texture Layer Material

Every terrain texture layer material runs on the [Terrain.Layer Shader](shader-ref-terrain-layer.md). For this shader to behave correctly, run all of your terrain materials through a "high-pass" in whatever DCC tool you use beforehand.

**To apply or edit a material for a texture layer**

1. From Lumberyard Editor, pick **Tools**, **Other**, **Terrain Texture Layers**.

1. In **Terrain Texture Layers**, double-click the layer whose material you want to apply or edit.

1. In **Material Editor**, open the tree and pick your asset.

1. Adjust the settings and shader parameters as needed.

1. In **Terrain Texture Layers**, choose **Assign Material**.

1. Shut Material Editor.
