# Set Param Number, Set Param Vector3, Set Param Vector4, Finding The Material Parameter Name ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Set Param Number; Set Param Vector3; Set Param Vector4; Finding the Material Parameter Name; Shader Development Best Practices; Working with shaders and materials; Setting Decal Parameters; Working with Decals; Placing a Decal; Decal Projection Types; Working with Detail Maps; Displacement Mapping Best Practices; Setting Displacement Mapping Parameters.

## Set Param Number

### Set Param Number

Writes a new value into a material's numeric parameter for the entity you name.

**Contents**
+ [Inputs](#material-owner-set-param-number-input)
+ [Outputs](#material-owner-set-param-number-output)

![[setparamnumber, setparamnumbernode]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](component-script-canvas.md)** component attaches the current script.  You can also select another entity. For more information, see [Setting Entity Targets](script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to update. For more information, see [Finding the Material Parameter Name](material-param-names.md). |
| Number | Number | The new value to apply. |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

### Set Param Number

Assigns a number value to a material parameter.

**Contents**
+ [Inputs](#script-canvas-material-set-param-number-node-input)
+ [Outputs](#script-canvas-material-set-param-number-node-output)

![[setparamnumbernode, setparamnumber]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Kicks off the node. |
| Material | Material | The material under modification. |
| Param Name | String | Name of the material parameter being set. See [Finding the Material Parameter Name](material-param-names.md) for more. |
| Number | Number | The value to put in place. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires when the node has finished |

## Set Param Vector3

### Set Param Vector3

Writes a new value into a material's **Vector3** parameter for the entity you name.

**Contents**
+ [Inputs](#material-owner-set-param-vector3-input)
+ [Outputs](#material-owner-set-param-vector3-output)

![[setparamvector3, setparamvector3node]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](component-script-canvas.md)** component attaches the current script.  You can also select another entity. For more information, see [Setting Entity Targets](script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to update. For more information, see [Finding the Material Parameter Name](material-param-names.md). |
| Vector3 | Vector3 | The new value to apply. |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

### Set Param Vector3

Assigns a **Vector3** value to a material parameter.

**Contents**
+ [Inputs](#script-canvas-material-set-param-vector3-node-input)
+ [Outputs](#script-canvas-material-set-param-vector3-node-output)

![[set param vector3, setparamvector3]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Kicks off the node. |
| Material | Material | The material under modification. |
| Param Name | String | Name of the material parameter being set. See [Finding the Material Parameter Name](material-param-names.md) for more. |
| Vector3 | Vector3 | The value to put in place. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires once the node wraps up. |

## Set Param Vector4

### Set Param Vector4

Writes a new value into a material's **Vector4** parameter for the entity you name.

**Contents**
+ [Inputs](#material-owner-set-param-vector4-input)
+ [Outputs](#material-owner-set-param-vector4-output)

![[setparamvector4, setparamvector4node]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](component-script-canvas.md)** component attaches the current script.  You can also select another entity. For more information, see [Setting Entity Targets](script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to update. For more information, see [Finding the Material Parameter Name](material-param-names.md). |
| Vector4 | Vector4 | The new value to apply. |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

### Set Param Vector4

Writes a **Vector4** onto one of a material's parameters.

**Contents**
+ [Inputs](#script-canvas-material-set-param-vector4-node-input)
+ [Outputs](#script-canvas-material-set-param-vector4-node-output)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Fires the node. |
| Material | Material | Which material gets changed. |
| Param Name | String | Identifies the material parameter you intend to write.  See [Finding the Material Parameter Name](material-param-names.md) for details. |
| Vector4 | Vector4 | The value that gets assigned. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires once the node completes. |

## Finding the Material Parameter Name

### Finding the Material Parameter Name

Some **Script Canvas** editor nodes let you supply material parameter names. Within the **Material Editor**, those names live in these sections:
+ **Opacity Settings**
+ **Lighting Settings**
+ **Shader Params**

The **Opacity Settings** and **Lighting Settings** sections hold the common parameters, while the **Shader Params** section holds the ones tied to whichever shader is selected.

![[Find material parameter names in the Material Editor in Lumberyard Editor.]]

**To find the material parameter name**

1. In Lumberyard Editor, choose **Tools**, **Material Editor**.

1. Within the **Material Editor**, browse to the material file.

1. Hovering over a parameter in the **Opacity Settings**, **Lighting Settings**, and **Shader Params** sections reveals its script parameter name.
**Example**

In the case of **Diffuse Color (Tint)**, the script parameter name reads **diffuse**.
![[Find script parameter names in the Material Editor in Lumberyard Editor.]]
**Example**

In the case of **Emittance Map Gamma**, the script parameter name reads **EmmitanceMapGamma**.
![[Find shader-specific script parameter names in the Material Editor.]]

Every material ships with the parameter names listed below built in and commonly available.

**Material Param Names**

| Param | Type | Display Name | Description |
| --- | --- | --- | --- |
| opacity | Float | Opacity | Controls the degree of transparency, where 0 to 99 drives Alpha Blend while 100 yields Opaque and Alpha Test. |
| alpha | Float | AlphaTest | Applies the alpha mask and sharpens the transparent edge; 0 to 50 leans toward white, 50 to 100 leans toward black. |
| diffuse | Color | Diffuse Color (Tint) | Adds a tint to the material's diffuse color. Keep it white for physically based materials. |
| specular | Color | Specular Color | The hue and shininess of the reflective highlights. |
| shininess | Float | Smoothness | A smoothness or glossiness value that mimics how light reflects off the surface. |
| emissive_intensity | Float | Emissive Intensity (kcd/m2) | A brightness value mimicking light cast from the surface, giving an object a glow. |
| emissive_color | Color | Emissive Color | Adds a tint to the emissive color. |

## Shader Development Best Practices

### Shader Development Best Practices

Shaders give modern games the flexibility behind their rendering effects. So you don't have to juggle many shader permutations yourself, the shader compiler builds them for you as it parses the code, keeping that complexity out of sight. The trade-off is that this work demands high memory throughput and lengthy compile times.

Keep these guidelines and best practices in mind when authoring a custom shader for Lumberyard:
+ Check whether an existing shader can be reused or parameterized before you author a brand-new one.
+ Precompute whatever you can. Stash the results in textures or in the vertex shader and feed them through to vertex interpolators.
+ For performance, hold back on sincos (8 ALU), normalize (3 ALU), pow (3–9 ALU), divisions (3 ALU), and smoothstep, since each carries a steep execution cost.
+ Cram as much data as you can into each texture instead of issuing several texture lookups, which run expensively on consoles and older hardware.
+ Shader code compiles according to permutation flags drawn from sources such as material and runtime flags. Those flags are declared in these files:
  + `runtime.ext` – Holds every runtime flag that all shaders can share. Reviewing it helps you grasp how to add flags and how to wire a newly added shader into an existing runtime flag it needs.
  + `shader_name.ext`– These files declare the shader-specific flags surfaced in the **Material Editor**.
+ A large flag count breeds many shader permutations. You'll get the best results by keeping the number of flags fairly low.

**Compiling Shaders in Debug Mode**
When debugging shaders in tools like RenderDoc, Nsight, or Pix, switching on shader debug information matters. Shaders ship optimized by default and withhold debug information that might help you. The `r_ShadersDebug` console variable turns that information on when you need it.

**To enable shader debug compiler options**

1. For a clean compile, deleting your `lumberyard_version\dev\Cache\your_game\platform_type\user\cache\shaders` directory first is recommended.

1. Using a text editor, open the `lumberyard_version\dev\system_windows_pc.cfg` file.

1. Append the console variable below to that file.

```
   r_ShadersDebug=3
   ```

That console variable adjusts the DX11 compile flags so optimizations switch off (`/Od`) and debugging information switches on (`/Zi`).

1. Save the file. Lumberyard will automatically compile new shaders.
Although certain console variables can be tweaked at runtime, adding this one to the `system_windows_pc.cfg` file is recommended. See [Using the Console Window](console-intro.md) for more.

## Working with shaders and materials

### Working with shaders and materials

Materials, textures, and shaders are tightly linked. To build a material, you pick a shader and then define properties and attributes the shader uses to render the object, such as color, specularity, and texture. The shader, in turn, fully determines the object's appearance. Lumberyard runs on physically-based rendering (PBR) shaders, which draw on real physical laws and material properties to describe how light meets object surfaces. The upshot is that game-object materials read as realistic across every lighting condition. See [Shader Rendering System](mat-shaders-intro.md) for more.

Computer monitors work in the sRGB color space rather than RGB. sRGB affords finer precision in the darker tones the human eye notices most, and it also reduces banding artifacts. Always keep your monitor properly calibrated. Under sRGB, a 50% mid-gray isn't 0.5 or 127; it's 0.5 raised to the inverse of gamma 2.2, which lands at 187 in Adobe Photoshop. In Photoshop, set color management to sRGB and Gray-to-Gray Gamma 2.2. Gray frequently defaults to Dot Gain 20%, which shifts the alpha channel's color; a value of 127 then arrives in Lumberyard as 104 and produces inconsistencies.

The Material Editor is the main tool for building materials, doing texture mapping, configuring opacity and lighting effects, setting shader parameters, applying vertex deformations and tessellation, and more, as pictured below.

![[Image NOT FOUND]]

**Topics**
+ [Concepts](graphics-concepts.md)
+ [Shader Rendering System](mat-shaders-intro.md)
+ [Shader Reference](shader-ref-intro.md)
+ [Selecting Material Surface Type](mat-surface-types.md)
+ [Setting Material Opacity](mat-opacity.md)
+ [Setting Material Lighting and Color Settings](mat-color-lighting.md)
+ [Material ID Mapping in Autodesk 3ds Max](mat-3dsmax-material-id-mapping.md)
+ [Working with Textures](mat-texture-intro.md)
+ [Working with Substances](mat-substances.md)
+ [Working with Blend Layers](mat-maps-blend.md)
+ [Parallax Mapping](mat-maps-parallax-intro.md)
+ [Using Vertex Colors](mat-vertex-colors.md)
+ [Customizing Post-Processing Effects](effect-groups-customizing-intro.md)
+ [Toon Shading (Experimental Feature)](graphics-rendering-toon-shading.md)
+ [Order-Independent Transparency](graphics-rendering-order-independent-transparency.md)

## Setting Decal Parameters

### Setting Decal Parameters

Run through the procedures below to set up decal mapping parameters.

### To set decal parameters in the Rollup Bar

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

You'll find most decal parameters in the Rollup Bar on the **Objects** tab, under **Misc**, **Decal**.

![[Image NOT FOUND]]

**To set decal parameters in the Rollup Bar**

1. Within the Rollup Bar, under **Objects**, click **Misc**, **Decal**.

1. Under **Decal Params**, tune the parameters below:
   + **ProjectionType** – Pick a projection type from the drop-down: **Planar**, **ProjectOnStaticObjects**, **ProjectOnTerrain**, and **ProjectOnTerrainAndStaticObjects**.
   + **Deferred** – Turn this on to allow deferred decal projection.
   + **View Distance Multiplier** – Sets how far away the decal stays visible. It defaults to 1, and raising it extends the visibility range.
   + **SortPriority** – Determines whether this decal draws over another decal.
   + **Projection Depth** – Sets how deep (how far) the decal projects from the object, which can also influence how decals blend.

### To set shader decal parameters

A handful of decal parameters live in the Material Editor under **Shader Params**.

![[Image NOT FOUND]]

**To set decal mapping parameters**

1. In Lumberyard Editor, click **Tools**, **Material Editor**.

1. Click the **Add New Item** button.

1. Pick a decals folder, then a subfolder, and click **Save**. The new material is then selected for you with its default settings.

1. Under **Shader Generation Params**, select **Decal**.

1. Right-click the decal you just made and click **Assign to Selected Objects**.

1. Under **Shader Params**, tune the values of the parameters below:

1. **Decal Alpha Falloff** – Sets the power applied to the decal alpha.

1. **Decal Alpha Multiplier** – Sets the multiplier applied to the decal alpha.

1. **Decal Diffuse Opacity** – Sets the opacity multiplier that fades out the decal's diffuse color.

## Working with Decals

### Working with Decals

A decal is a non-repeating image or texture projected onto an object's surface or onto terrain. Product labels and logos, wall artwork, signs, and surface cracks are typical examples.

Decals can liven up dull textures and knit level elements such as brushes and terrain together. Placed well, they also make transitions between many different objects look seamless. Only the [Illum Shader](shader-ref-illum.md) supports decals.

**Note**
A decal applied to an object a player can move will not travel along with that object.

**Topics**
+ [Decal Projection Types](mat-maps-decal-types.md)
+ [Placing a Decal](mat-maps-decal-placing.md)
+ [Setting Decal Parameters](mat-maps-decal-creating.md)
+ [Debugging Decal Mapping Issues](material-maps-decal-debug.md)

## Placing a Decal

### Placing a Decal

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Follow the steps below to drop a decal into your level.

**Note**
A decal applied to an object a player can move will not travel along with that object.

**To place a decal**

1. In Lumberyard Editor, click the top **Follow Terrain** button.

1. Within the Rollup Bar, click **Objects, Misc, Decal**.

1. Drag the detail into the level, then click to set it down.

1. Through the **Edit** menu, move, rotate, or scale the decal however you need.

1. For manual placement, tick the **Reorientate** check box and position the decal using the mouse shortcuts below. This can speed up placement enormously.

1. `Ctrl+Click `: Move the decals to the desired position

1. `Alt+Click `: Scales the decal along the X, Y axes

1. `Ctrl+Alt+Click `: Rotates the decal around the z-axis

**To place a decal on vegetation**

1. Switch on deferred projection so the decal hugs the vegetation's contours:

1. In Lumberyard Editor, in the **Rollup Bar**, under **Objects**, click **Misc**, **Decal**.

1. Under **Decal Params**, tick the **Deferred** check box. For details on projection types, see [Decal Projection Types](mat-maps-decal-types.md).

1. Turn on the `r_deferredDecalsOnDynamicObjects` console variable so the decal shows on the vegetation:

1. In Lumberyard Editor, click the **X** icon in the **Console** section.
![[Image NOT FOUND]]

1. Within the **Console Variables** window, search for `r_deferredDecalsOnDynamicObjects`

1. Give the value any positive number, such as 1.

1. Close the **Console Variables** window to keep the new value.

1. Follow the placement instructions above for the decal.

## Decal Projection Types

### Decal Projection Types

Several projection types exist for decals. Switch type by selecting the decal and altering its **ProjectionType** value.

### Planar Projection

Of all the types, planar projection costs the least in performance. The decal shows at the same spot as the object's center. Reserve planar projection for flat surfaces, or the decal can look like it's floating.

### Deferred Projection

Deferred projection is an easy way to make decals follow object contours; it resembles planar projection but runs slower. For that reason, prefer planar projection whenever you can.

You switch deferred projection on by ticking the **Decal Params, Deferred** check box.

### ProjectOnTerrain Projection

Here the decal projects straight onto the terrain, skipping any objects that would otherwise catch the projection.

### ProjectOnStaticObjects Projection

The decal projects onto an object's geometry along the direction opposite the blue z-axis. This runs automatically as a deferred pass.

### ProjectOnTerrainAndStaticObjects Projection

Blending ProjectOnStaticObjects with ProjectOnTerrain, this type shows the decal on the terrain and on objects alike. It too runs automatically as a deferred pass.

## Working with Detail Maps

### Working with Detail Maps

Detail mapping is an easy way to layer macro surface detail onto a surface at fairly low memory and performance cost. Keep the following best practices in mind:
+ Keep the resolution as low as you can for best performance (512x512 or under).
+ Head off artifacts by raising the tiling scale.
+ Lower the contrast on the detail diffuse and gloss.

Unified detail mapping (UDM) is essentially a detail map run in reverse. A normal detail map adds finer detail the nearer you get; UDM does the reverse, helping define large shapes seen from afar. Because tiled textures already supply close-up detail, bigger details are what's needed to read shapes well at a distance.

### Setting Up Detail Map Textures

You configure detail map parameters in the Material Editor.

**To set Detail Map parameters**

1. In Lumberyard Editor, click **Tools**, **Material Editor**.

1. From the left tree, choose a suitable texture.

1. In the right pane, under **Shader Generation Params**, click the **the Detail Mapping** check box.

1. Under **Shader Params**, set values for the parameters below.

1. **Detail bump scale**: Governs how visible the normal map is. Raising the value makes the normal map show through more.

1. **Detail diffuse scale**: Governs how visible the diffuse map (or AO map) is. Raising the value makes the normal map show through more.

1. **Detail gloss scale**: Governs how visible the gloss map is. Raising the value makes the gloss map show through more.

## Displacement Mapping Best Practices

### Displacement Mapping Best Practices

To get the best outcome when building displacement maps, follow the best practices below.

**Content Creation Practices**
+ Store the displacement map in your texture's alpha channel. This map type ignores the RGB values, which you can leave empty.
+ Apply the _displ suffix. For instance, `road.tif` becomes `road_displ.tif`.

**Game Implementation Practices in Lumberyard**
+ In Lumberyard Editor, dial the performance up to **High** or **Very High** for your target platform.

**To set the graphics performance for your target platform**

1. In Lumberyard Editor, choose **Edit**, **Editor Settings**, **Graphics Performance**.

1. Choose your platform, then choose the performance setting.
+ The console variable `e_ShadowsTessellateCascades=1` turns on shadows for tessellated geometry. Reach for this console variable sparingly, because the feature drives up performance cost.
+ Apply the **Displacement Map** preset to hold _displ textures, where height maps become A8 textures. If no displacement shows, open the texture file in the **Material Editor** and check the preview render; should the file not be A8, repair the preset, save, and reload.
+ In the **Material Editor**, under **Shader Generation Params**, choose the **Displacement mapping** parameter. Then, under **Texture Maps**, assign the displacement map to the **Height Map** parameter.

## Setting Displacement Mapping Parameters

### Setting Displacement Mapping Parameters

**To apply displacement mapping to an object**

1. In Lumberyard Editor, click **Tools**, **Material Editor**.

1. From the left tree, choose the asset you want.

1. In the right pane, under **Shader Generation Params**, select **Displacement mapping**.

1. Under **Shader Params**, tune the values of the parameters below to get the effect you want.

1. **Displacement bias** – Shifts the plane on which displacement is applied. This cuts down gaps in meshes and stops objects from displacing other objects sitting above them.

1. **Displacement height scale** – Adjusts the overall height of the displacement.
