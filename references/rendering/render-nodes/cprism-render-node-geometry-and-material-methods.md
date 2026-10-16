# Render Nodes: CPrismRenderNode metrics, bounds, position and material methods, Creating a New Render Node following context



```cpp
#include "StdAfx.h"
#include "PrismRenderNode.h"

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

```cpp
case eERType_PrismObject:
{
    return new CPrismRenderNode();
}
```


Prerequisites: [owning Render Nodes context](overview.md), [CPrismRenderNode declaration and render-node creation setup](creating-a-new-render-node.md), [constructor, transform and Render methods](creating-a-new-render-node-complete-example.md).

Include `PrismRenderNode.h` in `3DEngine.cpp`, then insert the shown complete case into the existing `C3DEngine::CreateRenderNode` switch. Retain its other cases and default behavior.
