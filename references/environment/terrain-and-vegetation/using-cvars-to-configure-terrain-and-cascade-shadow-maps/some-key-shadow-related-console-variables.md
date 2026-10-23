# Using CVARs to Configure Terrain and Cascade Shadow Maps

<a id="source-using-cvars-to-configure-terrain-and-cascade-shadow-maps"></a> <a id="source-using-cvars-to-configure-terrain-and-cascade-shadow-maps-1"></a> <a id="source-some-key-shadow-related-console-variables"></a>

In Amazon Lumberyard, console variables (CVARs) are how you configure terrain and cascade shadow maps — the latter also called gradient shadow maps, or GSMs. This topic lists the main shadow-related console variables and walks you through saving the changes you make to them. It also points you toward discovering further related console variables.

**Topics**
+ [Some Key Shadow-Related Console Variables](some-key-shadow-related-console-variables.md)
+ [Saving Console Variable Changes](sys-spec-shadows-console-variables.md)
+ [Finding Other Shadow-Related Console Variables](sys-spec-shadows-console-variables.md)
+ [Tutorial: Using Console Variables to Tune Cascade Shadows](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-tuning.md)

### Some Key Shadow-Related Console Variables

A selection of the console variables that configure shadows, gradient shadow maps, and the associated debug modes appears in the table below.

****

| Console Variable | Type | Description |
| --- | --- | --- |
| e_GsmCastFromTerrain | int | Specifies that shadows are cast from terrain. Off by default. |
| e_GsmDepthBoundsDebug | int | Shows bounding volumes related to gradient shadow maps. |
| e_GsmLodsNum | int | Specifies the number of gradient shadow map levels of detail (LOD).  Valid values: `0` to `7`. |
| e_GsmRange | float | Size of the LOD 0 gradient shadow map area in meters.  Default value: `3` meters |
| e_GsmRangeStep | float | Specifies a step value to multiply the previous range by to determine the range of the next GSM LOD. To determine the step size, use the following guidelines: If `e_GsmRange` is `3`, cascade 0 is 3m. If `e_GsmRangeStep` is `3`, the following values result. Cascade 1 is 3m x 3m = 9m; cascade 2 is 9m x 3m = 27m; cascade 3 is 27m x 3m = 81m; cascade 4 is 81m x 3m = 243m. |
| e_GsmStats | int | When enabled, shows debug information about shadow cascades.  `0` = Off (default) `1` = On |
| e_ObjShadowCastSpec | int | Specifies that objects that have a shadow cast spec less than or equal to the specified value cast shadows.  Default value: `4` |
| e_ParticleShadowsNumGSMs | int | Specifies the number of shadow GSMs that are used for particle shadows.  Default value: `3` |
| e_ParticlesShadows | int | Enables shadows on particles.  `0` = Off `1` = On (default) `2` = Force |
| e_Shadows | int | Activates the drawing of shadows.  `0` = Off `1` = On (default) |
| e_ShadowsBlendCascades | int | Softens the blend between shadow cascade regions. `0` = Off `1` = On (default) |
| e_ShadowsBlendCascadesVal | float | Specifies the width of the region across which two cascades blend.  Default value: `0.75` |
| e_ShadowsCascadesDebug | int | For debugging purposes, draws each shadow cascade with a different color on screen.  `0` = Off (default) `1` = On |
| e_ShadowsCastViewDistRatio | float | Specifies the view distance ratio for shadow maps that cast from objects. Default value: `1` |
| e_ShadowsClouds | int | Enables shadows for clouds. `0` = Off `1` = On (default) |
| e_ShadowsConstBias | float | Specifies the shadow slope bias for shadow generation. The shadow bias is the distance from where the shadows are cast to where they can be received. Default value: `1` |
| e_ShadowsConstBiasHQ | float | Specifies the shadow slope bias for shadow generation in high quality mode. When shadow mode is set to high quality, the value of `e_ShadowsConstBiasHQ` or `e_ShadowsConstBias` is used, whichever is smaller.  Default value: `0.05` |
| e_ShadowsDebug | int | Displays a debug viewport for shadow maps. `0` = Off (default) `1` = On |
| e_ShadowsLodBiasFixed | int | Specifies the number of LOD levels that simplify mesh for shadow map generation.  Default value: `0` |
| e_ShadowsMaxTexRes | int | Sets the maximum resolution of the shadow map. Typical values are `256` for faster performance, `512` for a balance of performance and quality, and `1024` for higher quality.  Default value: `1024`  Larger values can cause texture thrashing warnings. To compensate, increase the value of `r_DynTexMaxSize`. |
| e_ShadowsPoolSize | int | Uses the formula *e_ShadowsPoolSize * e_ShadowsPoolSize* to set the size of the shadow pool. The shadow pool is the texture atlas used for rendering shadows from individual light points. Depending on the quality required, each light uses a different sized portion of the shadow map. |
| e_ShadowsResScale | float | Specifies the resolution scale for an individual shadow inside the shadow pool for use by point lights. Determines how much of the shadow pool atlas to use when rendering the shadows for a light entity.  Default value: `4` |
| e_ShadowsSlopeBias | float | Specifies the shadow slope bias. The shadow slope bias is the distance from where shadows are cast to where they can be received, scaled by the slope of the geometry. Default value: `1` |
| e_ShadowsSlopeBiasHQ | float | Specifies the shadow slope bias in high quality mode. When shadow mode is set to high quality, the value of `e_ShadowsSlopeBiasHQ` or `e_ShadowsSlopeBias` is used, whichever is smaller.  Default value: `0.25` |
| e_ShadowsTessellateCascades | int | Specifies the maximum cascade number to render tessellated shadows. In cascades higher than the specified value, objects render shadows without tessellation. Default value: `1`  Use this console variable to optimize performance. |
| e_ShadowsTessellateDLights | int | Enables or disables tessellation for shadows cast by local lights.  `0` = Off (default) `1` = On |
| e_ShadowsUpdateViewDistRatio | int | Specifies the view distance ratio for shadow maps that update for the shadow pool.  Default: `256` |
| e-ShadowsOnAlphaBlend | int | Enables shadows on alpha blend. `0` = Off (default) `1` = On |
| r_DrawNearShadows | int | Enables shadows for near objects.  `0` = Off  `1` = On (default) |
| r_DynTexMaxSize | int | Specifies the maximum dynamic texture size. Use in conjunction with `e_ShadowsMaxTexRes`.  Default value: `80` |
| r_FogShadows | int | Enables deferred volumetric fog shadows. `0` = Off `1` = Standard resolution (default) `2` = Reduced resolution |
| r_fogShadowsWater | int | Enables volumetric fog shadows for water volumes. 0 = Off  1 = On (default) |
| r_ShadowJittering | float | Specifies the shadow map jittering radius. Values set by this CVAR are overwritten by ToD animation as soon as the ToD changes. 0 = OffDefault value: `2.5` |
| r_ShadowPoolMaxFrames | int | Specifies the maximum number of frames during which a shadow can exist in the shadow pool.  Default value: `0` |
| r_ShadowPoolMaxTimeslicedUpdatesPerFrame | int | Specifies the maximum number of time-sliced shadow pool updates that are allowed per frame.  Default value: `0` |
| r_ShadowsCache | int | Replaces all sun cascades above the specfied value with a cached (static) shadow map.  `0` = No cached shadows. `1` = Replace the first and following cascades. `2` = Replace the second and following cascades. […] Default value: `5` |
| r_ShadowsCacheFormat | int | Specifies the texture format for shadow cache. `0` = Use D32 texture format. `1` = Use D16 texture format. Default value: `1` |
| r_ShadowsCacheResolutions | string | Specifies the resolution of the shadow cache per cascade.  Default value: `4214` |
| r_ShadowsPCFiltering | int | Specifies whether to use Percentage Closer Filtering (PCF) for shadows. `0` = Off  `1` = On (default) |
| r_ShadowsScreenSpace | int | Specifies whether to include screen space tracing in shadow computations. Screen space tracing helps to reduce artifacts caused by limited shadow map resolution and biasing. Use in cutscenes for better shadows on character faces.  `0` = Off (default) `1` = On   This effect is applied only in the near range. |
| r_ShadowsUseClipVolume DUMPTODISK | int | Specifies whether shadows use clip volume. `0` = Off `1` = On (default) |
| sys_spec_shadows | int | A console variable group that applies settings to certain shadow variables to configure shadow quality. A higher value signifies higher quality. Valid values: `1` to `8` For information on the console variables included in this group and how their settings are affected, see [sys_spec_shadows Console Variables](sys-spec-shadows-console-variables.md). |
