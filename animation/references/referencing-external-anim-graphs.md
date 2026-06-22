# Referencing External Anim Graphs, Using Debug Mode To Refine The Simulation, Working With Camera Screen Effects, Using Cvars To Configure Terrain And Cascade Shadow Maps

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Referencing External Anim Graphs; Using Debug Mode to Refine the Simulation; Working with camera screen effects; Using CVARs to Configure Terrain and Cascade Shadow Maps.

## Referencing External Anim Graphs

### Referencing External Anim Graphs

Wrangling a node-based animation system that runs to thousands of nodes is no small task. Although the hierarchical nodes in Lumberyard's **EMotion FX Animation Editor** ease some of that burden, sweeping changes to game logic across the board remain tricky.

From Lumberyard version 1.18 onward, **Animation Editor** reference nodes let you point at external animation graph (anim graph) files. Doing so trims the size and intricacy of anim graphs and cuts down on mistakes. A reference node acts as the root state machine of whatever anim graph it points to and always produces a single pose.

**Topics**
+ [Benefits](#character-animation-editor-anim-graph-referencing-benefits)
+ [Using External Anim Graphs](#character-animation-editor-using-external-anim-graphs)
+ [Best Practices for Using Referenced Anim Graphs](#character-animation-editor-anim-graph-reference-best-practices)

### Benefits

Referencing anim graphs pays off in several ways:
+ **Sharing anim graph pieces or snippets**– You can craft reusable anim graph pieces or snippets and drop them into any number of other anim graphs. You might, say, assemble a single locomotion anim graph segment that every character shares while keeping the rest unique. Referencing spares you from copying and pasting that same anim graph at each point of use.
+ **Ease of maintenance** – A shared anim graph lives in just one location for upkeep. Copied-and-pasted anim graphs, by contrast, each demand separate maintenance.
**Note**
Since altering a referenced anim graph can disrupt how another behaves, staying on top of your referencing hierarchy matters. For more information, see [Best Practices for Using Referenced Anim Graphs](#character-animation-editor-anim-graph-reference-best-practices).
+ **Greater ease of collaboration** – Keeping anim graphs cleanly separated lets several people author animation for different characters at the same time.

### Using External Anim Graphs

Here you'll learn to add reference nodes inside the **Animation Editor**, hook external anim graphs up to them, and then view and manage the graphs you've referenced.

**To create a reference to an external anim graph**

1. In the **Animation Editor**, do one of the following:
   + From the **Anim Graph** grid, right-click and pick **Create Node**, **Sources**, **Reference**.
![[Create a reference node from the Anim Graph grid.]]
   + Open the **Anim Graph Palette** tab, then drag the **Reference** node out of **Sources** and drop it onto the grid.
![[Drag a reference node from the Anim Graph Palette to the Anim Graph grid.]]

Once added, the new reference node shows up purple within the **Anim Graph** grid.
![[A new reference node in the Anim Graph grid.]]

1. Click the **Reference** node to select it; selecting it turns the node orange.
![[Click a reference node to see its attributes.]]

Within the **Attributes** tab, the **Reference** section lists this reference node's attributes.
****
[[See the AWS documentation website for more details]]

1. Over on the **Attributes** tab, next to **Anim graph**, click the (**...**) icon.
![[Click to browse to an external anim graph for the reference node.]]

1. When the **Pick EMotion FX Anim Graph** dialog box opens, choose the `.animgraph` file to bind to the reference node and click **OK**.
![[Choose the anim graph to assign to the reference node.]]

1. Back in the **Anim Graph** grid, double-click that reference node to reveal the nodes held inside the referenced anim graph.
![[Double-click the Reference node.]]

1. Keep double-clicking to descend through the nested nodes. Here, for instance, the referenced anim graph holds a **StateMachine** node, and that **StateMachine** node in turn holds an **EntryNode** and an **ExitNode**.
![[Double-click the next node.]]

Viewed this way, a referenced anim graph is read-only.
![[Referenced anim graphs in the Animation Editor are read-only.]]

1. Where you currently sit in the node hierarchy is shown along the top of the grid. Click any node name there to jump back to an earlier node.
![[Click a node name to see the node in the Anim Graph grid.]]

1. At the **Anim Graph** grid's upper right, click the navigation page icon.
![[Click the Toggle Navigation Pane icon.]]

The navigation pane slides open along the grid's right edge and lays out the node hierarchy. Every loaded anim graph appears in this pane. The current node's name is shown in bold. Each node's color signals its type — entry nodes show green, exit nodes show red, for example.
![[The navigation pane showing the node hierarchy]]

1. To make edits to an external anim graph, right-click the reference node it's bound to and pick **Open '***filename***.animgraph' file**. Edits you make there propagate to every anim graph that references it.
![[Right-clicking a reference node to edit the anim graph that is assigned to it.]]

### Best Practices for Using Referenced Anim Graphs

Keep these recommended practices in mind when referencing anim graphs:
+ **Keep track of your referencing hierarchy** – Maintaining a chart of your anim graphs and how they reference one another is one good way to stay on top of the hierarchy. Such a chart lets developers and testers see at a glance which anim graphs a given change touches. It also reveals whether the anim graph in front of you is itself referenced by another.
+ **Directory hierarchy** – Mirror your referencing hierarchy in how you lay out anim graph directories and files. As an example, anim graphs sitting higher in the hierarchy reference assets deeper down, never the other way around.
+ **Minimize parameter count** – Hold the parameter count in referenced anim graphs as low as you can, since a large number of parameters drives up complexity.
+ **Manage motion sets effectively** – For handling motion sets while referencing anim graphs, weigh these approaches:
  + Keep motion sets separate, with each one holding the motions for a single anim graph.
  + Build a single large motion set for a leader anim graph. That set would carry the leader's motions plus every motion any of the referenced anim graphs draws on.
**Note**
Either approach still lets the referenced anim graph be tested on its own.

### Tips for Working with Referenced Anim Graphs

Steer clear of these habits while working with referenced anim graphs:
+ **Changing an anim graph that is referenced by another** – Editing an anim graph that some other anim graph references risks breaking its behavior. Strip a parameter that the other anim graph relies on, for example, and that parameter falls back to its default value. The result can be behavior you didn't expect.
+ **Renaming, moving, or deleting an anim graph** – Renaming, relocating, or removing an anim graph alters its asset ID. As a result, every anim graph pointing at the renamed, moved, or deleted one needs updating too. With a system tracking your referencing hierarchy in place (as noted in [Best Practices](#character-animation-editor-anim-graph-reference-best-practices)), spotting which anim graphs are affected and which need fixing becomes straightforward.

## Using Debug Mode to Refine the Simulation

### Using Debug Mode to Refine the Simulation

The steps below walk through using debug mode to polish how the simulated object moves.

**To use debug mode for the simulation**

1. Within the **Anim Graph** panel, hit the play icon to start the anim graph running.
**Example**

Drag the speed slider down to slow the animation. Notice how the tassel passes through the actor's neck and arm.
![[Slow down the animation to see how the simulated object moves with the actor.]]

1. On the **SimulatedObject0** node, click the right-corner box, which switches on debug rendering for that node.
**Example**
![[Enable debug mode for the simulated object in the anim graph.]]

1. While in debug mode, the following are available to you.

1. Click the ![[Image NOT FOUND]] icon to hide the simulated object colliders.

1. Click the ![[Image NOT FOUND]] icon to hide the joint collision radius.
**Example**

While debug mode is on, the render window shows these elements:
   + Simulated object colliders – Whatever colliders the simulated object runs into. They render in light gray.
   + Joint angle limit cones – The simulating joint's angle. These cones render in light pink.
   + Joint collision radius – How large the collision radius is on a joint. The radius renders in dark gray.

Clicking the first icon in the render window toggles the actor geometry off so that only the simulated objects remain visible.
![[Use the render window to preview how the a tassel moves and collides with the joint colliders.]]

1. Work through the following to correct the simulated object (tassel) movement.

1. Within the **Simulated Object** panel, pick `L_tassle_02_JNT`.

1. Over in the **Simulated Object Inspector**, choose **Pinned**, which anchors the second segment of the tassel so it stays put.

1. Set **Joint angle limit** to **80** so the joint swings more.

1. Within the **Simulated Object** panel, pick `L_tassle_03_JNT`.

1. In the **Simulated Object Inspector**, set **Radius** to **0.065**.

1. Work through the following to correct the simulated joint colliders (the actor's chest and arm).

1. Within the **Skeleton Outliner** panel, pick the `C_spine_04_JNT` you attached the simulated joint collider to.

1. In the **Simulated Object Inspector**, set **Radius** to **0.0.172**.

1. Within the **Skeleton Outliner** panel, pick the `L_arm_JNT` you attached the simulated joint collider to.

1. In the **Simulated Object Inspector**, set **Radius** to **0.0.101**.

1. Once the results look right to you, save the actor.

1. Turn debugging mode off by clicking the upper-right box on the **SimulatedObject0** node a second time.
**Example**

Below is the finished, debugged animation of the actor running. Notice that the tassel stays clear of the actor's body now.
![[View the final animation of the actor and the simulated object.]]

## Working with camera screen effects

### Working with camera screen effects

Rendering cameras let you set up custom viewpoints inside a level. You can fire them off through the Track View or via the **Enable Depth Of Field** Script Canvas node. They see heavy use in animated sequences.

To learn how to add and work with rendering cameras, see [Camera Entity].

### Depth of Field

For depth of field (DOF), Lumberyard relies on an efficient gather-based implementation. DOF adds realism to a scene by mimicking how an actual camera behaves. A broad depth of field keeps all or nearly all of the scene in focus, while a narrow one holds focus only on objects within a set distance of the camera.

![[Depth of Field]]

![[Image NOT FOUND]]

![[Image NOT FOUND]]

Switch depth of field on through the `r_depthOfFieldMode` console variable. For controlling it, turn to the Track View or the **Enable Depth Of Field** Script Canvas node.

### Motion Blur

Lumberyard's motion blur is a sample-weighted implementation, and its settings parallel the shutter speed controls of a real camera.

## Using CVARs to Configure Terrain and Cascade Shadow Maps

### Using CVARs to Configure Terrain and Cascade Shadow Maps

In Amazon Lumberyard, console variables (CVARs) are how you configure terrain and cascade shadow maps — the latter also called gradient shadow maps, or GSMs. This topic lists the main shadow-related console variables and walks you through saving the changes you make to them. It also points you toward discovering further related console variables.

**Topics**
+ [Some Key Shadow-Related Console Variables](#rendering-graphics-shadows-cvars-list)
+ [Saving Console Variable Changes](#rendering-graphics-shadows-cvars-persisting-console-variable-changes)
+ [Finding Other Shadow-Related Console Variables](#rendering-graphics-shadows-cvars-finding-additional-shadow-related-console-variables)
+ [Tutorial: Using Console Variables to Tune Cascade Shadows](rendering-graphics-shadows-tuning.md)

### Some Key Shadow-Related Console Variables

A selection of the console variables that configure shadows, gradient shadow maps, and the associated debug modes appears in the table below.

****

| Console Variable | Type | Description |
| --- | --- | --- |
| e_GsmCastFromTerrain | int | Specifies that shadows are cast from terrain. Off by default. |
| e_GsmDepthBoundsDebug | int | Shows bounding volumes related to gradient shadow maps. |
| e_GsmLodsNum | int | Specifies the number of gradient shadow map levels of detail (LOD).  Valid values: `0` to `7`. |
| e_GsmRange | float | Size of the LOD 0 gradient shadow map area in meters.  Default value: `3` meters |
| e_GsmRangeStep | float | Specifies a step value to multiply the previous range by to determine the range of the next GSM LOD. To determine the step size, use the following guidelines: If `e_GsmRange` is `3`, cascade 0 is 3m. If `e_GsmRangeStep` is `3`, the following values result. [[See the AWS documentation website for more details]] |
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
| sys_spec_shadows | int | A console variable group that applies settings to certain shadow variables to configure shadow quality. A higher value signifies higher quality. Valid values: `1` to `8` For information on the console variables included in this group and how their settings are affected, see [sys_spec_shadows Console Variables](#rendering-graphics-shadows-cvars-sys-spec-shadows-console-variables). |

### sys_spec_shadows Console Variables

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
  + Edit and save one of the console variable configuration files. For more information, see [Configuring Console Variables](console-intro.md#configuring-console-variables-cvars).
  + In a Lua script, use the following syntax to assign a value to the variable at startup:

```
    ConsoleRequestBus.Broadcast.ExecuteConsoleCommand('r_ConsoleVariable = Value')
    ```

### Finding Other Shadow-Related Console Variables

The Lumberyard Editor console window lets you hunt down more shadow-related console variables.

**To find additional shadow-related console variables**

1. From Lumberyard Editor, choose **Tools**, **Console**.

1. Within the console window, take one of the following actions to bring up the **Console Variables** search window.
![[Lumberyard Editor console window]]

1. Click the **X** icon beside the command entry area.

1. Right-click the command entry area.

1. Inside the **Console Variables** window, type **shadow** or **gsm** into **Search**.
![[Searching for console variables by keyword for shadow or gsm]]

1. For more on any console variable, hover the pointer over its name.

For more details on working with the Lumberyard Editor console, see [Using the Console Window](console-intro.md).
