# Render Nodes, Truetype Fonts, Additional Workflow, Best Practices Working With The Infinite Ocean Component ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Render Nodes; TrueType Fonts; Additional Workflow; Best Practices Working with the Infinite Ocean Component; Console Variables for the Infinite Ocean Component; Water Shader Material for the Infinite Ocean Component.

## Render Nodes

### Render Nodes

For drawing objects into a world, Lumberyard introduces two ideas: the render node and the render element. A render node stands for a general object inside the 3D engine. Among their roles, render nodes help assemble the hierarchy used for visibility culling, optionally take part in physics interactions, and drive rendering.

To actually render, a render node registers itself with the renderer and supplies a matching render element that carries out the object's drawing. Render objects assist with this, as the sample code below demonstrates.

### Creating a New Render Node

The example below builds a render node named **PrismObject**. It derives from `IRenderNode`, which is declared in `Code/CryEngine/CryCommon/IEntityRenderState.h`.

1. Add the interface for `IPrismObjectRenderNode` to `CryEngine/CryCommon/IEntityRenderState.h` to make it publicly available.

```
   struct IPrismRenderNode : public IRenderNode
   {
   	 ...
   };
   ```

1. Add a new enum to the list of already defined render nodes in `CryEngine/CryCommon/IEntityRenderState.h`.

```
   enum EERType
   {
   	 ...
   	 eERType_PrismObject,
   	 ...
   };
   ```

1. Add PrismObjectRenderNode.h to Cry3DEngine.

```
   #ifndef _PRISM_RENDERNODE_
   #define _PRISM_RENDERNODE_

#pragma once

class CPrismRenderNode : public IPrismRenderNode, public Cry3DEngineBase
   {
   public:
   	 // interface IPrismRenderNode
   	 ...

// interface IRenderNode
   	 virtual void SetMatrix(const Matrix34& mat);
   	 virtual EERType GetRenderNodeType();
   	 virtual const char* GetEntityClassName() const { return "PrismObject"; }
   	 virtual const char* GetName() const;
   	 virtual Vec3 GetPos(bool bWorldOnly = true) const;
   	 virtual bool Render(const SRendParams &rParam);
   	 virtual IPhysicalEntity* GetPhysics() const { return 0; }
   	 virtual void SetPhysics(IPhysicalEntity*) {}
   	 virtual void SetMaterial(IMaterial* pMat) { m_pMaterial = pMat; }
   	 virtual IMaterial* GetMaterial(Vec3* pHitPos = 0) { return m_pMaterial; }
   	 virtual float GetMaxViewDist();
   	 virtual void GetMemoryUsage(ICrySizer* pSizer);
   	 virtual const AABB GetBBox() const { return m_WSBBox; }
   	 virtual void SetBBox( const AABB& WSBBox ) { m_WSBBox = WSBBox; }

private:
   	 CPrismRenderNode();

private:
   	 ~CPrismRenderNode();

AABB m_WSBBox;
   	 Matrix34 m_mat;
   	 _smart_ptr< IMaterial > m_pMaterial;
   	 CREPrismObject* m_pRE;
   };

#endif // #ifndef _PRISM_RENDERNODE_
   ```

1.  Add PrismObjectRenderNode.cpp to Cry3DEngine.

```
   #include "StdAfx.h"
   #include "PrismRenderNode.h"

CPrismRenderNode::CPrismRenderNode() :m_pMaterial(0)
   {
                   m_mat.SetIdentity();
                   m_WSBBox = AABB(Vec3(-1, -1, -1), Vec3(1, 1, 1));
                   m_pRE = (CREPrismObject*) GetRenderer()->EF_CreateRE(eDATA_PrismObject);
                   m_dwRndFlags |= ERF_CASTSHADOWMAPS | ERF_HAS_CASTSHADOWMAPS;
   }

CPrismRenderNode::~CPrismRenderNode()
   {
                   if (m_pRE)
                                   m_pRE->Release(false);

Get3DEngine()->FreeRenderNodeState(this);
   }

void CPrismRenderNode::SetMatrix(const Matrix34& mat)
   {
                   m_mat = mat;
                   m_WSBBox.SetTransformedAABB(mat, AABB(Vec3(-1, -1, -1), Vec3(1, 1, 1)));
                   Get3DEngine()->RegisterEntity(this);
   }

const char* CPrismRenderNode::GetName() const
   {
                   return "PrismObject";
   }

void CPrismRenderNode::Render(const SRendParams& rParam, const SRenderingPassInfo &passInfo)
   {
     FUNCTION_PROFILER_3DENGINE;

if(!m_pMaterial)
                                   return;

// create temp render node to submit this prism object to the renderer
                   CRenderObject *pRO = GetRenderer()->EF_GetObject_Temp(passInfo.ThreadID());                     // pointer could be cached

if(pRO)
                   {
                                   // set basic render object properties
                                   pRO->m_II.m_Matrix = m_mat;
                                   pRO->m_ObjFlags |= FOB_TRANS_MASK;
                                   pRO->m_fSort = 0;
                                   pRO->m_fDistance = rParam.fDistance;

// transform camera into object space
                                   const CCamera& cam(passInfo.GetCamera());
                                   Vec3 viewerPosWS(cam.GetPosition());

// set render object properties
                                   m_pRE->m_center = m_mat.GetTranslation();

SShaderItem& shaderItem(m_pMaterial->GetShaderItem(0));

GetRenderer()->EF_AddEf(m_pRE, shaderItem, pRO, passInfo, EFSLIST_GENERAL, 0, SRendItemSorter(rParam.rendItemSorter));
                   }
   }

void CPrismRenderNode::GetMemoryUsage(ICrySizer* pSizer) const
   {
                   SIZER_COMPONENT_NAME(pSizer, "PrismRenderNode");
                   pSizer->AddObject(this, sizeof(*this));
   }

void CPrismRenderNode::OffsetPosition(const Vec3& delta)
   {
                   if (m_pRNTmpData) m_pRNTmpData->OffsetPosition(delta);
                   m_WSBBox.Move(delta);
                   m_mat.SetTranslation(m_mat.GetTranslation() + delta);
                   if (m_pRE) m_pRE->m_center += delta;
   }

void CPrismRenderNode::FillBBox(AABB & aabb)
   {
                   aabb = CPrismRenderNode::GetBBox();
   }

EERType CPrismRenderNode::GetRenderNodeType()
   {
                   return eERType_PrismObject;
   }

float CPrismRenderNode::GetMaxViewDist()
   {
                   return 1000.0f;
   }

Vec3 CPrismRenderNode::GetPos(bool bWorldOnly) const
   {
                   return m_mat.GetTranslation();
   }

IMaterial* CPrismRenderNode::GetMaterial(Vec3* pHitPos)
   {
                   return m_pMaterial;
   }
   ```

1.  To let client code spin up an instance of the new render node, extend this function in `/Code/CryEngine/Cry3DEngine/3DEngine.cpp`

```
   ...
   #include "PrismRenderNode.h"
   ...
   IRenderNode * C3DEngine::CreateRenderNode(EERType type)
   {
   	 switch (type)
   	 {
   	 ...
   	 case eERType_PrismObject:
   	 {
   		  IPrismRenderNode* pRenderNode = new CPrismRenderNode();
   		  return pRenderNode;
   	 }
   	 ...
   ```

## TrueType Fonts

### TrueType Fonts

Text on screen is rendered from font textures, and CryFont is what generates them. To see the range of font-rendering features, turn on the `r_DebugFontRendering` console variable. See [Configuring Console Variables](console-intro.md#configuring-console-variables-cvars) for more.

Its output does double duty: it exercises the functionality and serves as living documentation of how each feature is used.

### Supported Features

CryFont covers the features below:
+  Font shaders – Control how fonts look. They support multiple passes, each with its own offset and color, so you can produce shadows or outlines. The XML below is a sample font shader.

```
  <fontshader>
    <font path="VeraMono.ttf" w="288" h="416"/>
    <effect name="default">
      <pass>
        <color r="0" g="0" b="0" a="1"/>
        <pos x="1" y="1"/>
      </pass>
    </effect>
    <effect name="console">
      <pass>
        <color r="0" g="0" b="0" a="0.5"/>
        <pos x="2" y="2"/>
      </pass>
    </effect>
  </fontshader>
  ```

On the XML font element, the *w* and *h* attributes give the font texture's width and height. The sequence of passes in the XML sets the order they render in. A `<pass>` carrying no child elements renders with the defaults. Use the `<pos>` tag to shift the font, and the `<color>` tag to choose font color and set transparency (via the alpha channel *a*).
+ Unicode – To conserve memory, the default font omits some Unicode characters, but you're free to swap in others.
+ TrueType fonts as source – Held in a small cache texture. The usual characters are cached ahead of time, though updating them at runtime works fine too.
+ Colored text rendering
+ Adjustable transparency
+ Color variations within a string – Supplying **$0..9** selects whichever of the ten colors you want. To emit a literal $ symbol, write **$$**, and to disable the behavior, write **$o**.
+ Returns and tabs within a string
+ Text alignment
+ Computation of a string's width and height – Used internally to handle center and right alignment.
+ Font size variations – Bilinear filtering permits a little blurring, but with no mipmaps in play this feature is limited under minification.
+ Proportional and monospace fonts
+ Pixel-perfect rendering that maps each texel onto a pixel exactly, for the cleanest possible result.

### Useful Console Commands

The console commands below report on font rendering. See [Configuring Console Variables](console-intro.md#configuring-console-variables-cvars) for more.

**r_DebugFontRendering**
Surfaces details about the various font-rendering features — handy for confirming they work and for documenting their use.
+ 0=off
+ 1=display

**r_DumpFontNames**
Logs a list of fonts currently loaded.

**r_DumpFontTexture**
Writes out a chosen font's texture as a bitmap file. Run `r_DumpFontTexture` to retrieve the loaded font names.

## Additional Workflow

### Additional Workflow

Keep the following points in mind as you work with the **Infinite Ocean** component.

**Note**
At this time the `e_VolumetricFog` console variable doesn't play well with the **Infinite Ocean** component, which can produce rendering glitches in underwater fog.

### Slices
+ A slice may hold an entity carrying an **Infinite Ocean** component, though some slice capabilities aren't yet supported for it.
+ Dynamic spawning of a slice that holds an **Infinite Ocean** component works, but the component can't be loaded asynchronously for now.
+ Only a single **Infinite Ocean** component may run at once. Adding a second one to your level, or dropping in a slice carrying another, produces a console error.
+ A scene can hold several **Infinite Ocean** components loaded together, but it's on you to track which entity owns the active one.

As an illustration, the **Start Active** parameter in the **Entity Inspector** flips the active state of whichever entity carries the **Infinite Ocean** component.

That gives you a way to keep several **Infinite Ocean** components on hand, each tuned to its own look, decide which starts on (one enabled, the rest off), and swap the active one during run time to pick the ocean being drawn.

### Parent and Child Entities
+ The surface height of the **Infinite Ocean** component is driven through the entity's **[Transform](component-transform.md)** component.
+ Set the **Transform** component's z-axis to dial in the **Infinite Ocean** component's height.
+ Because the **Infinite Ocean** component honors hierarchical transforms, a parent transform above a nested child entity feeds into the component's height.

### Ocean Bottom

Switching on the ocean bottom adds an endless plane drawn underneath the ocean. Rendered solid black, it exists chiefly to correct the depth buffer behind the water wherever the level geometry runs out.
+ With the ocean bottom in use, the **Infinite Ocean** component's parent transform drives the ocean's height. Watch for visual artifacts when that height sits near or under `0` while the ocean bottom is on.
+ By default the ocean bottom rests at height `0` (z-axis of `0`), and the parent transform leaves this alone.
+ Because the ocean surface can be transformed freely, even to negative heights under `0`, the ocean bottom is always pinned to draw a minimum of `5` meters beneath the ocean surface.
**Note**
For now, the ocean bottom is adjustable only through code.
Go to the `lumberyard_version/dev/Engine/Shaders/HWScripts/CryFX` directory.
Within the `WaterOceanBottom.cfg` shader, assign a value to the `MIN_WATER_DEPTH` parameter.
+ For a nicer-looking ocean bottom around the area players can reach, the recommendation is to build a large bottom-ocean mesh and assign it a material that fits your level's look.

## Best Practices Working with the Infinite Ocean Component

### Best Practices Working with the Infinite Ocean Component

Consider these recommended practices as you work with the **Infinite Ocean** component.
+ A default ocean comes straight from the stock **Infinite Ocean** component parameters paired with the `ocean_default.mtl` material, and you're free to adjust those settings however you like.
**Note**
Editing the `ocean_default.mlt` material carries over to every level whose ocean relies on that material.
+ The hues feeding the ocean's look are adjustable.
  + On the **Infinite Ocean** component side, reach for the **Color** and **Near Fog Color** parameters. For more information, see [Fog](infinite-ocean-component-properties.md#infinite-ocean-component-properties-fog).
  + On the water material (`ocean_default.mlt`), turn to the **Diffuse Color** and **Specular Color** parameters. For more information, see [Water Shader Material for the Infinite Ocean Component](infinite-ocean-component-water-shader-material.md).
+ Combine reflections together with the underwater fog to land the water look you're after. For more information, see [Reflection](infinite-ocean-component-properties.md#infinite-ocean-component-properties-reflection) and [Fog](infinite-ocean-component-properties.md#infinite-ocean-component-properties-fog).
+ A drab environment yields drab reflections on the water, so build an engaging sky and a graded skyline. For a night setting, lean on bright accents like city lights.
+ Apply foam effects with restraint.
+ How far ocean reflections draw is bound to the terrain detail draw distance.

**To customize the ocean appearance for a specific level, do the following:**

1. Head to the `lumberyard_version/dev/Engine/EngineAssets/Materials/Water/ocean_default.mtl` directory and duplicate `ocean_default.mtl` into a separate file.

1. Point the **Infinite Ocean** component at that new file. See [General](infinite-ocean-component-properties.md#infinite-ocean-component-properties-general).

1. Within the Material Editor, tailor the material settings for the level you're on.

**Tip**
To keep performance healthy, the following is recommended:
Turn these parameters off when your level has no need for sun reflection.
Turn this parameter off when your level has no need for foam.
When caustic rendering isn't needed, drop the **Caustic Multiplier** parameter to `0` to switch it off.

## Console Variables for the Infinite Ocean Component

### Console Variables for the Infinite Ocean Component

The console variables below unlock advanced controls for the **Infinite Ocean** component. Most of the time these are best left as-is. For more information, see [Using the Console Window](console-intro.md).

****

| Console Variable | Description |
| --- | --- |
| `e_HwOcclusionCullingWater` | Sets ocean occlusion culling, which skips rendering the ocean while it's off-screen. Leaving this at its default of `1` is recommended. `0` = Off  `1` = On |
| `e_WaterOcean` | Turns the ocean on or off. `0` = Disables the ocean. `1` = Enables the ocean as normal. `2` = Enables the ocean and fog in one frame. This can cost a bit of performance while giving a slightly different look. |
| `e_WaterOceanFFT` | Turns fast Fourier transforms for water on or off. Because this variable depends on others, restrict its use to `sys_spec_water`. `0` = Off  `1` = On |
| `e_WaterTessellationSwathWidth` | Applies only to legacy-style oceans (non-FFT water). A negative value lets the triangle mesh build normally; a positive value sets how long the triangle strips in the mesh run. |
| `q_ShaderWater` | Governs the ocean's shader quality. Adjust this only alongside the other variables that `sys_spec_water` controls. Valid values: `0` to `3` |
| `r_WaterReflectionsMinVisiblePixelsUpdate` | The share of water-reflecting pixels that must be present to refresh the reflection each frame.  As an example, at `0.4` the water reflection refreshes every frame while the ocean fills at least 40% of the screen. Showing the reflection in the ocean takes a minimum of 40% of pixels.  Once the ocean drops below 40% of the screen, per-frame reflection updates stop. From there [r_WaterReflectionsMinVisUpdateDistanceMul](#r_WaterReflectionsMinVisUpdateDistanceMul) and [r_WaterReflectionsMinUpdateFactorMul](#r_WaterReflectionsMinUpdateFactorMul) set the update cadence. `0` to `1` |
| `r_WaterReflectionsMinVisUpdateDistanceMul` | Pair this multiplier with the r_WaterUpdateDistance console variable to govern how often the water reflection refreshes. The distance runs from where the camera sat when the reflection was last drawn to its current spot. |
| `r_WaterReflectionsMinUpdateFactorMul` | Multiplies the camera-to-water distance (this figure stays at `0.3` or below). Computed from the camera's position, it helps set the water reflection's update cadence, and it ignores whatever lies in the camera's view. |
| `r_WaterTessellationHW` | Turns DX11-style tessellated water on or off. Change this only together with the other variables that `sys_spec_water` controls. `0` = Off  `1` = On |
| `r_WaterUpdateDistance` | How far the camera typically has to travel before the reflection refreshes. Tune this distance through the `r_WaterReflectionsMinVisUpdateDistanceMul` console variable. `0` = Off  `1` = On |
| `r_WaterUpdateFactor` | Sets the interval between water reflection refreshes. |
| sys_spec_water | A special data-driven console variable that steers the other variables tied to the **Infinite Ocean** component and water volumes.  The variables it defines live in the `sys_spec_Water.cfg` file under the `lumberyard_version/dev/Engine/Config/CVarGroups/` directory. You rarely need to touch this file, and plenty of the variables it sets for various system specs have no bearing on the **Infinite Ocean** component. |

## Water Shader Material for the Infinite Ocean Component

### Water Shader Material for the Infinite Ocean Component

The **Infinite Ocean** component only works with a material built on the water shader, the default `ocean_default.mtl` file being one example. That water shader is a purpose-built shader Lumberyard reserves for drawing the ocean, layering on effects like reflection, ripple, and foam.

**Example Water Shader**
What follows shows one way to set up the water shader material inside the **Material Editor**.

![[Example Infinite Ocean component with the caustic parameters.]]

**Note**
While configuring water materials for the ocean, switch the **Water Volume** parameter off.
While configuring water material for other water volumes like lakes and rivers, switch the **Water Volume** parameter on.

For more information, see [Water Shader](shader-ref-water.md).

For lakes, rivers, and other bodies of water, use the [WaterVolume Shader](shader-ref-watervolume.md).

## See also

- [Water Volume](water-volume.md)
