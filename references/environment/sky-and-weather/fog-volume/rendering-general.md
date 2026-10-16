# Fog Volume: Rendering General, Fall Off Settings, Ramp (Volumetric Fog Only)

<a id="source-rendering-general"></a> <a id="source-fall-off-settings"></a> <a id="source-ramp-volumetric-fog-only"></a>

These are the rendering options on the **Fog Volume** component:

** Minimum spec**
The lowest specifications required for the fog volume to switch on.
Default: Low

**View distance multiplier**
Tunes the farthest view distance.
Default: `1`
Valid values: `0` to ∞ (infinity)

**Ignore vis. areas**
Sets whether the **Fog Volume** component reaches visible areas and clip volumes. When `true`, the fog volume leaves visible areas and clip volumes alone.
Default: `False`

**Affect this area only**
Sets whether the **Fog Volume** component touches only the given area. When `false`, the **Fog Volume** component is free to reach several visible areas and clip volumes.
Default: `False`

### Fall Off Settings

These are the fall off settings on the **Fog Volume** component:

**Longitude**
The direction of the fall off, or where the fog begins fading in world space. Set this to `0` so the fog begins fading along the east side of the **Fog Volume** component.
Default: `0`
Valid values: `0` to `360`

** Latitude**
The direction of the fall off, or where the fog begins fading in world space. Set this to `90` so the fog begins fading at the top of the **Fog Volume** component.
For details, see [Volumetric Fog Examples](density-noise-volumetric-fog-only.md).
Default: `90`
Valid values: `0` to `360`

**Shift**
Sets how far the fog density slides along the fall-off direction. A positive value pushes thicker fog layers toward the fall off direction of the fog volume, while a negative value pushes thicker layers the opposite way.
Default: `0`
Valid values: `-50` — `50`

**Scale**
Scales how the density spreads along the fall-off direction. Larger values make the fog fall off faster.
Default: `1`
Valid values: `-50` to `50`

### Ramp (Volumetric Fog Only)

These are the ramp options on the **Fog Volume** component:

**Start**
Sets where the fog density ramp begins, in meters.
Default: `1`
Valid values: `0` to `30000`

**End**
Sets where the fog density ramp ends, in meters.
Default: `50`
Valid values: `0` to `30000`

**Influence**
Sets how much the fog density ramp matters.
Default: `0`
Valid values: `0` to `1`


Prerequisites: [owning Fog Volume context](properties.md).
