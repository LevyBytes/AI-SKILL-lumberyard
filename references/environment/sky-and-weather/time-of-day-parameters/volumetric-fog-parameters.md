# Time of Day Parameters

<a id="source-volumetric-fog-parameters"></a> <a id="source-sky-light-parameters"></a> <a id="source-night-sky-parameters"></a> <a id="source-night-sky-multiplier-parameters"></a> <a id="source-cloud-shading-parameters"></a>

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


Prerequisites: [owning Time of Day Parameters context](sun-parameters.md).
