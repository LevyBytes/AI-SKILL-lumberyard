# Using CVARs to Configure Terrain and Cascade Shadow Maps

<a id="source-sys_spec_shadows-console-variables"></a> <a id="source-saving-console-variable-changes"></a> <a id="source-finding-other-shadow-related-console-variables"></a>

The console variables belonging to the `sys_spec_shadows` group are laid out in the table below. Each column gives the variable's value for `sys_spec_shadows` settings 1 through 8, and the last column carries the defaults.

****

| sys_spec_shadows | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | Default |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| e_GsmLodsNum | 3 | 4 | 4 | 4 | 4 | 5 | 5 | 5 | 5 |
| e_GsmRange | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 | 3 |
| e_ObjShadowCastSpec | 1 | 1 | 1 | 1 | 1 | 2 | 3 | 4 | 3 |
| e_ParticlesShadows | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| e_Shadows | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| e_ShadowsBlendCascades | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| e_ShadowsCastViewDistRatio | 0.8 | 0.8 | 0.8 | 0.8 | 0.8 | 1 | 1 | 1 | 1 |
| e_ShadowsClouds | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| e_ShadowsLodBiasFixed | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |
| e_ShadowsMaxTexRes | 512 | 512 | 512 | 512 | 512 | 1024 | 1024 | 1024 | 1024 |
| e_ShadowsOnAlphaBlend | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| e_ShadowsPoolSize | 1024 | 1024 | 1024 | 1024 | 4096 | 4096 | 4096 | 4096 | 4096 |
| e_ShadowsResScale | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 4 |
| e_ShadowsTessellateCascades | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| e_ShadowsTessellateDLights | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| e_ShadowsUpdateViewDistRatio | 256 | 256 | 256 | 256 | 256 | 256 | 256 | 256 | 256 |
| r_DrawNearShadows | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 |
| r_FogShadows | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 1 | 2 |
| r_FogShadowsWater | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| r_ShadowJittering | 0 | 0 | 0 | 0 | 1 | 1 | 2.5 | 2.5 | 2.5 |
| r_ShadowPoolMaxFrames | 30 | 30 | 30 | 30 | 30 | 30 | 30 | 0 | 30 |
| r_ShadowPoolMaxTimeslicedUpdatesPerFrame | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 | 100 |
| r_ShadowsCache | 4 | 4 | 4 | 4 | 4 | 4 | 4 | 5 | 4 |
| r_ShadowsCacheFormat | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 |
| r_ShadowsCacheResolutions | 3162,2107 | 3162,2107 | 3162,2107 | 3162,2107 | 3162,2107 | 6324,4214 | 6324,4214 | 4214 | 6324,4214 |
| r_ShadowsPCFiltering | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| r_ShadowsUseClipVolume | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

### Saving Console Variable Changes

Whatever CVAR edits you make at the console aren't persisted to your level or editing session on their own. To keep them, you can turn to configuration files or to a Lua script.

**To save console variable changes**
+ Do one of the following:
  + Edit and save one of the console variable configuration files. For more information, see [Configuring Console Variables](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md#configuring-console-variables-cvars).
  + In a Lua script, use the following syntax to assign a value to the variable at startup:

```
    ConsoleRequestBus.Broadcast.ExecuteConsoleCommand('r_ConsoleVariable = Value')
```


### Finding Other Shadow-Related Console Variables

The Lumberyard Editor console window lets you hunt down more shadow-related console variables.

**To find additional shadow-related console variables**

1. From Lumberyard Editor, choose **Tools**, **Console**.

1. Within the console window, take one of the following actions to bring up the **Console Variables** search window.
Illustration: Lumberyard Editor console window ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-cvars.md)).

1. Click the **X** icon beside the command entry area.

1. Right-click the command entry area.

1. Inside the **Console Variables** window, type **shadow** or **gsm** into **Search**.
Illustration: Searching for console variables by keyword for shadow or gsm ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/rendering-graphics-shadows-cvars.md)).

1. For more on any console variable, hover the pointer over its name.

For more details on working with the Lumberyard Editor console, see [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md).

Prerequisites: [owning Using CVARs to Configure Terrain and Cascade Shadow Maps context](some-key-shadow-related-console-variables.md).
