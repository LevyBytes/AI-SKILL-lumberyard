# Console Variables for the Infinite Ocean Component: Console Variables for the Infinite Ocean Component

<a id="source-console-variables-for-the-infinite-ocean-component"></a> <a id="source-console-variables-for-the-infinite-ocean-component-1"></a>

The console variables below unlock advanced controls for the **Infinite Ocean** component. Most of the time these are best left as-is. For more information, see [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md).

****

| Console Variable | Description |
| --- | --- |
| `e_HwOcclusionCullingWater` | Sets ocean occlusion culling, which skips rendering the ocean while it's off-screen. Leaving this at its default of `1` is recommended. `0` = Off  `1` = On |
| `e_WaterOcean` | Turns the ocean on or off. `0` = Disables the ocean. `1` = Enables the ocean as normal. `2` = Enables the ocean and fog in one frame. This can cost a bit of performance while giving a slightly different look. |
| `e_WaterOceanFFT` | Turns fast Fourier transforms for water on or off. Because this variable depends on others, restrict its use to `sys_spec_water`. `0` = Off  `1` = On |
| `e_WaterTessellationSwathWidth` | Applies only to legacy-style oceans (non-FFT water). A negative value lets the triangle mesh build normally; a positive value sets how long the triangle strips in the mesh run. |
| `q_ShaderWater` | Governs the ocean's shader quality. Adjust this only alongside the other variables that `sys_spec_water` controls. Valid values: `0` to `3` |
| `r_WaterReflectionsMinVisiblePixelsUpdate` | The share of water-reflecting pixels that must be present to refresh the reflection each frame.  As an example, at `0.4` the water reflection refreshes every frame while the ocean fills at least 40% of the screen. Showing the reflection in the ocean takes a minimum of 40% of pixels.  Once the ocean drops below 40% of the screen, per-frame reflection updates stop. From there r_WaterReflectionsMinVisUpdateDistanceMul and r_WaterReflectionsMinUpdateFactorMul set the update cadence. `0` to `1` |
| `r_WaterReflectionsMinVisUpdateDistanceMul` | Pair this multiplier with the r_WaterUpdateDistance console variable to govern how often the water reflection refreshes. The distance runs from where the camera sat when the reflection was last drawn to its current spot. |
| `r_WaterReflectionsMinUpdateFactorMul` | Multiplies the camera-to-water distance (this figure stays at `0.3` or below). Computed from the camera's position, it helps set the water reflection's update cadence, and it ignores whatever lies in the camera's view. |
| `r_WaterTessellationHW` | Turns DX11-style tessellated water on or off. Change this only together with the other variables that `sys_spec_water` controls. `0` = Off  `1` = On |
| `r_WaterUpdateDistance` | How far the camera typically has to travel before the reflection refreshes. Tune this distance through the `r_WaterReflectionsMinVisUpdateDistanceMul` console variable. `0` = Off  `1` = On |
| `r_WaterUpdateFactor` | Sets the interval between water reflection refreshes. |
| sys_spec_water | A special data-driven console variable that steers the other variables tied to the **Infinite Ocean** component and water volumes.  The variables it defines live in the `sys_spec_Water.cfg` file under the `lumberyard_version/dev/Engine/Config/CVarGroups/` directory. You rarely need to touch this file, and plenty of the variables it sets for various system specs have no bearing on the **Infinite Ocean** component. |
