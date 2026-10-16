# Render Nodes: Creating a New Render Node

<a id="source-creating-a-new-render-node"></a>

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


Prerequisites: [owning Render Nodes context](overview.md).
