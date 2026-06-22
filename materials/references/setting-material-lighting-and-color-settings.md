# Setting Material Lighting And Color Settings, Clone, Get Param Color, Get Param Number ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Setting Material Lighting and Color Settings; Clone; Get Param Color; Get Param Number; Get Param Vector3; Load by Name; Debugging Decal Mapping Issues; Get Material; Get Param Vector4; Is Ready; Material Owner Nodes; On Ready; Set Material; Set Param Color.

## Setting Material Lighting and Color Settings

### Setting Material Lighting and Color Settings

The Material Editor lets you dial in color along with specular reflection and lighting effects such as specularity, glossiness, and glow.

Enter the diffuse, specular, or emissive color values as RGB, or choose them through the **Colors** dialog box. To open that dialog box, click the color swatch beside the parameter. From there the color picker lets you set hue, saturation, and luminance using either standard or custom colors.

**To set lighting and color settings for a material**

1. In Lumberyard Editor, click **Tools**, **Material Editor**.

1. In the left pane, select the asset that you want to modify.

1. Under **Lighting Settings**, set values for the following parameters:

**Material Lighting and Color Settings**

| Parameter | Description |
| --- | --- |
| Diffuse Color | The base color of a material. |
| Specular Color | How bright and what color a material's reflection is when light strikes the object. Higher values yield a shinier material, and gray-scale values drive the reflective brightness. Pick a tint with the color picker to color the specular reflection. |
| Smoothness | How crisp or sharp the specular reflection appears. At 10 or below the reflection scatters; above 10 it sharpens. Glossiness can't exist without a specular color (reflection), since glossiness governs the reflection's sharpness. |
| Emissive Color | Lets objects give off light and stay visible in darkness. Use it to brighten objects. In contrast to glow, it casts no light onto other objects, and it won't function under deferred shading. |
| Emissive Intensity | Lets objects glow and mimic light pouring from very bright surfaces. Apply it in dark scenes for things like monitors, lamps, fire, and neon. Unlike emissive color, it does cast light onto nearby objects. A diffuse texture's RGB channel can set the glow color and its alpha channel can drive glow mapping, letting you mask out pixels where you want little or no glow. Glow works with the Cloth, HumanSkin, and Illum shaders, and you toggle it through the r_Glow console variable. |

## Clone

### Clone

Produces a duplicate of the material you specify. That material has to be in memory already for the node to locate it; when it can't be found, the node returns `Invalid`.

![[materialclone, clonematerial, materialclonenode, clonematerialnode]]

There are times you'll want to hold onto the material for use later on. See **[Material Variables](script-canvas-variable-material-node.md)** for details.

**Warning**
Avoid firing this node every frame. A fresh copy of the material is made each time the **In** event arrives.

**Contents**
+ [Inputs](#material-clone-node-input)
+ [Outputs](#material-clone-node-output)

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material | Material | The material to be cloned. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Material | Material | The cloned material. |

## Get Param Color

### Get Param Color

Hands back a material parameter expressed as a color value.

**Contents**
+ [Inputs](#material-get-param-color-node-input)
+ [Outputs](#material-get-param-color-node-output)

![[getparamcolornode, getparamcolormaterial, getcolorparam]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material | Material | The material to query. |
| Param Name | String | The name of the material parameter to return. For more information, see [Finding the Material Parameter Name](material-param-names.md). |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Color | Color | The queried value. If the parameter is not found, the value is (0, 0, 0, 0). |

### Get Param Color

Hands back the value of a material's color parameter for the entity you name.

**Contents**
+ [Inputs](#material-owner-get-param-color-node-input)
+ [Outputs](#material-owner-get-param-color-node-output)

![[getparamcolor, getparamcolornode]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](component-script-canvas.md)** component attaches the current script.  You can also select another entity. For more information, see [Setting Entity Targets](script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to query. For more information, see [Finding the Material Parameter Name](material-param-names.md). |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at `1`. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Color | Color | The queried value. If the parameter is not found, the value is (0, 0, 0, 0). |

## Get Param Number

### Get Param Number

Hands back a material parameter expressed as a numeric value.

**Contents**
+ [Inputs](#material-get-param-number-node-input)
+ [Outputs](#material-get-param-number-node-output)

![[getparamnumber, getparamnumbernode]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material | Material | The material to query. |
| Param Name | String | The name of the material parameter to return. For more information, see [Finding the Material Parameter Name](material-param-names.md). |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Number | Number | The queried value. If the parameter is not found, the value is 0. |

### Get Param Number

Hands back the value of a material's numeric parameter for the entity you name.

**Contents**
+ [Inputs](#material-owner-get-param-number-node-input)
+ [Outputs](#material-owner-get-param-number-node-output)

![[getparamnumbernode, getparamnumber]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](component-script-canvas.md)** component attaches the current script. You can also select another entity. For more information, see [Setting Entity Targets](script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to query. For more information, see [Finding the Material Parameter Name](material-param-names.md). |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Number | Number | The queried value. If the parameter is not found, the value is 0. |

## Get Param Vector3

### Get Param Vector3

Hands back a material parameter expressed as a **Vector3** value.

**Contents**
+ [Inputs](#material-get-vector3-param-node-input)
+ [Outputs](#material-get-vector3-param-node-output)

![[getparamvector3, getvector3param, getparamvector3node]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material | Material | The material to query. |
| Param Name | String | The name of the material parameter to return. For more information, see [Finding the Material Parameter Name](material-param-names.md). |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Vector3 | Vector3 | The queried value. If the parameter is not found, the value is (0, 0, 0). |

### Get Param Vector3

Hands back the value of a material's **Vector3** parameter for the entity you name.

**Contents**
+ [Inputs](#material-owner-get-param-vector3-node-input)
+ [Outputs](#material-owner-get-param-vector3-node-output)

![[getparamvector3node, getparamvector3]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](component-script-canvas.md)** component attaches the current script.  You can also select another entity. For more information, see [Setting Entity Targets](script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to query. For more information, see [Finding the Material Parameter Name](material-param-names.md). |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Vector3 | Vector3 | The queried value. If the parameter is not found, the value is (0, 0, 0). |

## Load by Name

### Load by Name

Locates and hands back the material whose name you give, loading it first if it isn't already in memory.

**Contents**
+ [Inputs](#material-load-by-name-node-input)
+ [Outputs](#material-load-by-name-node-output)

![[loadbynamenode, loadbyname]]

There are times you'll want to hold onto the material for use later on. See **[Material Variables](script-canvas-variable-material-node.md)** for details.

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Material Name | String | The path name of a material to find and load. For more information, see [Finding the Material Name](finding-materials-by-name.md). |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Material | Material | The material that was found. Returns Invalid if the material is not found. |

## Debugging Decal Mapping Issues

### Debugging Decal Mapping Issues

Below are several approaches for debugging decals.

### Debugging Deferred Decals

What a deferred decal costs hinges on how many objects it projects across, how heavy the geometry is, and how much overdraw it produces.

To see how costly rendering a given deferred decal is, set the console variable (CVAR) `r_deferredDecalsDebug` to a value of `1`. See [Using the Console Window](console-intro.md) for more.

Inside the Lumberyard Editor viewport, deferred decals draw in red, green, and blue, and those colors signal how expensive each one is to render.
+ Red = expensive
+ Green = medium
+ Blue = cheap

Aim to position deferred decals such that they appear mostly blue.

### Debugging Decal Flicker

Should a placed decal flicker, work through these guidelines to confirm it is set up correctly.
+ Open the **Material Editor** and, in the **Shader Generation Params** pane, confirm the **Decal** parameter is turned on for every submaterial.
+ Look for overlapping layers that also have the **Decal** parameter on. The **Sort Priority** parameter decides which decal sits above the other, with higher **Sort Priority** values rendering on top of lower ones. See the [Decal Component Properties](component-decal.md#component-decal-properties) for more.
+ Aside from the decals themselves, the mesh should carry no overlapping triangles. Don't offset along the surface normal, since that can still fail in certain cases and create floating parallax artifacts.

## Get Material

### Get Material

Hands back the entity's current material.

**Contents**
+ [Inputs](#material-owner-get-material-input)
+ [Outputs](#material-owner-get-material-output)

![[getmaterialnode, getmaterial]]

**Note**
Should you call **Get Material** after using the **[Set Material](material-owner-set-material.md)** node with an invalid material, **Get Material** gives back the entity's default material rather than `Invalid`.

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](component-script-canvas.md)** component attaches the current script. You can also select another entity. For more information, see [Setting Entity Targets](script-canvas-referencing-entities.md). |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Material | Material | The entity’s current material. |

## Get Param Vector4

### Get Param Vector4

Hands back the value of a material's **Vector4** parameter for the entity you name.

**Contents**
+ [Inputs](#material-owner-get-param-vector4-node-input)
+ [Outputs](#material-owner-get-param-vector4-node-output)

![[getparamvector4node, getparamvector4]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](component-script-canvas.md)** component attaches the current script.  You can also select another entity. For more information, see [Setting Entity Targets](script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to query. For more information, see [Finding the Material Parameter Name](material-param-names.md). |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Vector4 | Vector4 | The queried value. If the parameter is not found, the value is (0, 0, 0, 0). |

### Get Param Vector4

Hands back a material parameter as a **Vector4** value.

**Contents**
+ [Inputs](#script-canvas-material-get-vector4-param-node-input)
+ [Outputs](#script-canvas-material-get-vector4-param-node-output)

![[getparamvector4, getparamvector4node]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Fires the node. |
| Material | Material | The material being queried. |
| Param Name | String | Name of the material parameter to read back. See [Finding the Material Parameter Name](material-param-names.md) for more. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires once the node wraps up. |
| Vector4 | Vector4 | The value read back. Should the parameter be missing, it comes out as (0, 0, 0, 0). |

## Is Ready

### Is Ready

Reports whether the material owner has finished loading its assets and the material is now ready.

**Contents**
+ [Inputs](#material-owner-is-material-owner-ready-input)
+ [Outputs](#material-owner-is-material-owner-ready-output)

![[isreadynode, isready]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](component-script-canvas.md)** component attaches the current script. You can also specify another entity. For more information, see [Setting Entity Targets](script-canvas-referencing-entities.md). |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |
| Boolean | Boolean | Indicates whether the material owner is ready, so that request functions can be called. |

## Material Owner Nodes

### Material Owner Nodes

The **Script Canvas** editor gives you two avenues for working with materials. This section covers handling a material on one individual entity. Whenever you alter the entity that owns the material, that entity's material is cloned automatically, so your edits leave other entities sharing the same material untouched.

An entity counts as a *material owner* when it carries a component that supports materials. The **[Mesh](component-static-mesh.md)** and **[Decal](component-decal.md) ** components qualify; the **[Actor](component-actor.md)** component does not yet.

You can also reach and change materials directly, which touches every entity the material is applied to. See [Material Nodes](script-canvas-materials-nodes.md) for that.

**Important**
The material asset may not yet exist the first time the script activates (through `OnActivate` in Lua or the **On Graph Start** node in **Script Canvas**), depending on the material owner type. This can happen while assets are still loading. To work around it, use the **[On Ready](material-owner-on-material-owner-ready-node.md)** node rather than **On Graph Start**, or use the **[Is Ready](material-owner-is-material-owner-ready.md)** node.

**Topics**
+ [Get Material](material-owner-get-material.md)
+ [Get Param Color](material-owner-get-param-color-node.md)
+ [Get Param Number](material-owner-get-param-number-node.md)
+ [Get Param Vector3](material-owner-get-param-vector3-node.md)
+ [Get Param Vector4](material-owner-get-param-vector4-node.md)
+ [Is Ready](material-owner-is-material-owner-ready.md)
+ [On Ready](material-owner-on-material-owner-ready-node.md)
+ [Set Material](material-owner-set-material.md)
+ [Set Param Color](material-owner-set-param-color.md)
+ [Set Param Number](material-owner-set-param-number.md)
+ [Set Param Vector3](material-owner-set-param-vector3.md)
+ [Set Param Vector4](material-owner-set-param-vector4.md)

## On Ready

### On Ready

This node fires once the material owner has finished loading its assets. Using this event to drive the **Get Param*** and **Set Param*** nodes (for instance the **[Get Param Color](material-owner-get-param-color-node.md)** and **[Set Param Color](material-owner-set-param-color.md)** nodes) is recommended. If you don't, the material asset may not be ready when the script first activates. A **[Mesh](component-static-mesh.md)** component, for example, holds off loading its mesh until at least one frame past the script's start.

**Contents**
+ [Inputs](#material-owner-on-material-owner-ready-node-input)
+ [Outputs](#material-owner-on-material-owner-ready-node-output)

![[onmaterialownerreadynode, onmaterialownerready]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](component-script-canvas.md)** component attaches the current script.  You can also specify another entity. For more information, see [Setting Entity Targets](script-canvas-referencing-entities.md). |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the material owner's material is available for use. |

## Set Material

### Set Material

Assigns an entity's material. When the material is `Invalid`, the node clears the entity's material override, and the entity falls back on its default material if one exists.

**Contents**
+ [Inputs](#material-owner-set-material-input)
+ [Outputs](#material-owner-set-material-output)

![[setmaterialnode, setmaterial]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](component-script-canvas.md)** component attaches the current script. You can also select another entity. For more information, see [Setting Entity Targets](script-canvas-referencing-entities.md). |
| Material | Material | The new material. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

## Set Param Color

### Set Param Color

Writes a new value into a material's color parameter for the entity you name.

**Contents**
+ [Inputs](#material-owner-set-param-color-input)
+ [Outputs](#material-owner-set-param-color-output)

![[setparamcolornode, setparamcolor]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Triggers the node. |
| Source | EntityID | References a specific entity from which events are generated. By default, it references **Self**, the entity to which the **[Script Canvas](component-script-canvas.md)** component attaches the current script.  You can also select another entity. For more information, see [Setting Entity Targets](script-canvas-referencing-entities.md). |
| Param Name | String | The name of the material parameter to update. For more information, see [Finding the Material Parameter Name](material-param-names.md). |
| Color | Color | The new value to apply. |
| Material ID | Number | If the material owner has a multimaterial, use this parameter to select a specific submaterial. IDs start at 1. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Sends when the node is finished. |

### Set Param Color

Assigns a color value to a material parameter.

**Contents**
+ [Inputs](#script-canvas-material-set-param-color-node-input)
+ [Outputs](#script-canvas-material-set-param-color-node-output)

![[setparamcolor, setparamcolornode]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Fires the node. |
| Material | Material | The material being changed. |
| Param Name | String | Name of the material parameter you're setting. See [Finding the Material Parameter Name](material-param-names.md) for more. |
| Color | Color | The value to write in. |

### Outputs

****

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires once the node wraps up. |
