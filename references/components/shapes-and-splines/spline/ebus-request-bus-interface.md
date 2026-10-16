# Spline: EBus Request Bus Interface

<a id="source-ebus-request-bus-interface"></a>

The request functions below pair with the `SplineComponentRequestBus` EBus interface so your game's other components can communicate. The **Spline** component additionally relies on `VertexContainer` functions. For further detail, see [Vertex Containers](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-vertex-container.md).

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetSpline | Hands back a constant pointer to the spline type underneath. Use it to test the spline against raycasts and positions. You can also ask for details such as the spline's length, along with its position, normal, and tangent at points along its length. | None | AZ::ConstSplinePtr | Yes |
| ChangeSplineType | Swaps the spline type. The `AZ::u64` value points to the RTTI hash of the underlying spline type.  As an example, `AZ::LinearSpline::RTTI_Type().GetHash())`. | AZ::u64 | None | Yes |
| SetClosed | Sets whether the spline runs as a closed loop or an open one. | Boolean | None | Yes |

**Example**
The script below makes use of the request bus interface.

```
local spline = SplineComponentRequestBus.Event.GetSpline(self.entityId);
 
  
-- GetNearestAddressPosition
local posSplineQueryResult = spline:GetNearestAddressPosition(Vector3(0, 0, 0));
  
local posSplineQueryResultsplineAddress = posSplineQueryResult.splineAddress
local posSplineQueryResultsplineAddress_segmentIndex = posSplineQueryResult.splineAddress.segmentIndex
local posSplineQueryResultsplineAddress_segmentFraction = posSplineQueryResult.splineAddress.segmentFraction
local posSplineQueryResultdistanceSq = posSplineQueryResult.distanceSq
-- GetNearestAddressRay
local raySplineQueryResult = spline:GetNearestAddressRay(Vector3(10, -1, 0), Vector3(0, -1, 0));
local raySplineQueryResultsplineAddress_segmentIndex = raySplineQueryResult.splineAddress.segmentIndex
local raySplineQueryResultsplineAddress_segmentFraction = raySplineQueryResult.splineAddress.segmentFraction
local raySplineQueryResultdistanceSq = raySplineQueryResult.distanceSq
local raySplineQueryResultrayDistance = raySplineQueryResult.rayDistance
local splineAddressFromDistance = spline:GetAddressByDistance(3.0);
local splineAddressFromFraction = spline:GetAddressByFraction(0.75);
  
-- Test SplineAddress Constructor (1 param)
local splineAddress_1 = SplineAddress(2);
 
-- Test SplineAddress Constructor (2 params)
local splineAddress_2 = SplineAddress(1, 0);
  
spline:GetPosition(splineAddress_1)
spline:GetNormal(splineAddress_1)
spline:GetTangent(splineAddress_1)
spline:GetLength(splineAddress_1)
spline:GetSplineLength()
spline:GetSegmentLength(1)
spline:GetSegmentCount()
spline:GetSegmentGranularity()
  
local aabb = spline:GetAabb(Transform.CreateIdentity());
  
local closed = spline:IsClosed();
local firstVertex = spline.vertexContainer[1];
local lastVertex = spline.vertexContainer[spline.vertexContainer:Size()];
 
-- Attention: You can use the bus interface directly, but here (at the moment at least) indexing will start from 0, not 1 as is the norm in Lua. Instead, you should use the functions directly on the VertexContainer, listed below
SplineComponentRequestBus.Event.AddVertex(self.entityId, lastVertex + Vector3(1, 2, 3));
SplineComponentRequestBus.Event.UpdateVertex(self.entityId, 0, firstVertex + Vector3(1, 2, 3));
SplineComponentRequestBus.Event.InsertVertex(self.entityId, spline.vertexContainer:Size() - 1, lastVertex + Vector3(1, 2, 3));
SplineComponentRequestBus.Event.RemoveVertex(self.entityId, spline.vertexContainer:Size() - 1);
SplineComponentRequestBus.Event.ClearVertices(self.entityId);
  
-- Prefer these functions - indexing will start from 1
spline.vertexContainer:AddVertex(lastVertex + Vector3(1, 2, 3));
spline.vertexContainer:UpdateVertex(1, firstVertex + Vector3(1, 2, 3));
spline.vertexContainer:InsertVertex(spline.vertexContainer:Size(), lastVertex + Vector3(1, 2, 3));
spline.vertexContainer:RemoveVertex(spline.vertexContainer:Size());
spline.vertexContainer:ClearVertices();
```


Prerequisites: [owning Spline context](properties.md).
