# Polygon Prism Shape: Example Polygon Prism Component EBus Request

<a id="source-example-polygon-prism-component-ebus-request"></a>

This script puts the request bus interface to use.

```
-- PolygonPrism Interface
  
local polygonPrism = PolygonPrismShapeComponentRequestBus.Event.GetPolygonPrism(self.entityId);
  
local height = polygonPrism.height
polygonPrism.vertexContainer:Size()
local vertex = polygonPrism.vertexContainer[1]
  
PolygonPrismShapeComponentRequestBus.Event.SetHeight(self.entityId, 5.0);
  
-- VertexContainer interface
local firstVertex = polygonPrism.vertexContainer[1];
local lastVertex = polygonPrism.vertexContainer[polygonPrism.vertexContainer:Size()];
 
-- Attention: You can use the bus interface directly, but here (at the moment at least) indexing will start from 0, not 1 as is the norm in Lua. Instead, you should use the functions directly on the VertexContainer, listed below
PolygonPrismShapeComponentRequestBus.Event.AddVertex(self.entityId, Vector2(10, 10));
PolygonPrismShapeComponentRequestBus.Event.UpdateVertex(self.entityId, 0, firstVertex + Vector2(5, 5));
PolygonPrismShapeComponentRequestBus.Event.InsertVertex(self.entityId, polygonPrism.vertexContainer:Size() - 1, lastVertex);
PolygonPrismShapeComponentRequestBus.Event.RemoveVertex(self.entityId, polygonPrism.vertexContainer:Size() - 1);
PolygonPrismShapeComponentRequestBus.Event.ClearVertices(self.entityId);
  
-- Prefer these functions - indexing will start from 1
polygonPrism.vertexContainer:AddVertex(lastVertex + Vector2(5, 5));
polygonPrism.vertexContainer:UpdateVertex(1, firstVertex + Vector2(10, 10));
polygonPrism.vertexContainer:InsertVertex(polygonPrism.vertexContainer:Size(), lastVertex + Vector2(2, 2));
polygonPrism.vertexContainer:RemoveVertex(polygonPrism.vertexContainer:Size());
polygonPrism.vertexContainer:Clear();
```


Prerequisites: [owning Polygon Prism Shape context](component-properties.md).
