# Time of Day Parameters: Sun Ray Effects Parameters, Advanced Parameters, Filters Parameters, Depth of Field Parameters, Shadows Parameters

<a id="source-sun-ray-effects-parameters"></a> <a id="source-advanced-parameters"></a> <a id="source-filters-parameters"></a> <a id="source-depth-of-field-parameters"></a> <a id="source-shadows-parameters"></a>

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


Prerequisites: [owning Time of Day Parameters context](sun-parameters.md).
