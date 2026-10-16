# Time of Day Parameters

<a id="source-time-of-day-parameters-creating-rivers-applying-a-river-material-creating-roads-"></a> <a id="source-overview"></a> <a id="source-time-of-day-parameters"></a> <a id="source-time-of-day-parameters-1"></a> <a id="source-sun-parameters"></a> <a id="source-fog-parameters"></a>

Configure the parameters below to dial in your sun, fog, and shadow settings.

**Topics**
+ [Sun Parameters](sun-parameters.md)
+ [Fog Parameters](sun-parameters.md)
+ [Volumetric Fog Parameters](volumetric-fog-parameters.md)
+ [Sky Light Parameters](volumetric-fog-parameters.md)
+ [Night Sky Parameters](volumetric-fog-parameters.md)
+ [Night Sky Multiplier Parameters](volumetric-fog-parameters.md)
+ [Cloud Shading Parameters](volumetric-fog-parameters.md)
+ [Sun Ray Effects Parameters](sun-ray-effects-parameters.md)
+ [Advanced Parameters](sun-ray-effects-parameters.md)
+ [Filters Parameters](sun-ray-effects-parameters.md)
+ [Depth of Field Parameters](sun-ray-effects-parameters.md)
+ [Shadows Parameters](sun-ray-effects-parameters.md)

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
