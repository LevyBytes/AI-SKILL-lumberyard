# Render Nodes: Creating a New Render Node complete example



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
```

Prerequisites: [owning Render Nodes context](overview.md), [CPrismRenderNode declaration and render-node creation setup](creating-a-new-render-node.md), [metrics, bounding and material methods](cprism-render-node-geometry-and-material-methods.md).
