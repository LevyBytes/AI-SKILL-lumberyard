# Vertex Containers

<a id="source-vertex-containers"></a> <a id="source-vertex-containers-1"></a> <a id="source-vertex-container-interface"></a> <a id="source-fixedvertices-interface"></a> <a id="source-variablevertices-interface"></a> <a id="source-vertexcontainerinterface"></a> <a id="source-ebus-request-bus-interface-example"></a>

`VertexContainer` is both a concrete type and an interface that a number of Lumberyard component buses draw on. The **[Polygon Prism Shape](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md)** component and the **[Spline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)** component implement it directly, while the **[Navigation Area](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-nav-area.md)** component makes use of it indirectly.

### Vertex Container Interface

A vertex container gives you the means to access, change, add, and remove vertices. It exposes several interfaces, each one layered on top of the last.

Those interfaces are:

**Contents**
+ [FixedVertices Interface](vertex-containers.md)
+ [VariableVertices Interface](vertex-containers.md)
+ [VertexContainerInterface](vertex-containers.md#source-vertexcontainerinterface)

### FixedVertices Interface

`FixedVertices` is the most basic of them. It offers `GetVertex` and `UpdateVertex` functions for the vertices held in a container, plus a `Size` function reporting how many vertices the container holds.

Since the vertex count is fixed, you cannot add or remove vertices. An array or an `AZStd::fixed_vector` will do to implement this interface.

### VariableVertices Interface

Everything `FixedVertices` does, the `VariableVertices` interface does too, and on top of that it adds `AddVertex`, `InsertVertex`, and `RemoveVertex` functions. `VariableVertices` further supplies a helper named `Empty` that reports whether a container holds any elements or none at all.

To put the `VariableVertices` interface into practice, reach for either an `AZStd::vector` or a `VertexContainer`.

### VertexContainerInterface

The `VertexContainerInterface` opens up everything the prior two interfaces offer along with the `VertexContainer` type. As a convenience, it also adds `SetVertices` and `ClearVertices` functions that can replace every vertex or wipe them all in a single call. The `SetVertices` function accepts a `vertices` parameter holding the full list of vertices to store.

**Note**
A `VertexContainer` owns the vertices it can reach; they are not kept somewhere else (a `VertexContainer` is not a view).

As noted, the **Spline** component EBus and the **Polygon Prism** component EBus implement the `VertexContainerInterface`. The **Navigation Area** component taps the interface too, by way of its reliance on the **Polygon Prism Shape** component. Internally, every one of these components leans on the `VertexContainer` type to keep track of its vertices.

For more on the interfaces within the `VertexContainerInterface`, look at the code and code comments in the `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Math\VertexContainerInterface.h` file.

For more on the `VertexContainer` type, look at the code and code comments in the `lumberyard_version\dev\Code\Framework\AzCore\AzCore\Math\VertexContainer.h` file.

**Note**
A `VertexContainer` can hold `Vector2` or `Vector3` types. Which vector type it uses is locked in at compile time, back when the type is created. That helps certain components which forbid moving points on the `Z` (vertical) axis and treat points purely in two dimensions. The **Polygon Prism** component uses the `Vector2` type.

### EBus Request Bus Interface Example

Below is a sample Lua script that uses the `RequestBus` interface.

```
local firstVertex = <type_with_vertex_container>.vertexContainer[1];
local lastVertex = <type_with_vertex_container>.vertexContainer[spline.vertexContainer:size()];
  
...RequestBus.Event.AddVertex(self.entityId, lastVertex + Vector3(1, 2, 3));
...RequestBus.Event.UpdateVertex(self.entityId, 0, firstVertex + Vector3(1, 2, 3));
...RequestBus.Event.InsertVertex(self.entityId, spline.vertexContainer:size() - 1, lastVertex + Vector3(1, 2, 3));
...RequestBus.Event.ClearVertices(self.entityId);
...RequestBus.Event.RemoveVertex(self.entityId, spline.vertexContainer:size() - 1);
  
-- Note: In Lua, use the member functions of VertexContainer, which start indexing from 1
.vertexContainer:AddVertex(lastVertex + Vector3(1, 2, 3));
.vertexContainer:UpdateVertex(1, firstVertex + Vector3(1, 2, 3));
.vertexContainer:InsertVertex(spline.vertexContainer:size(), lastVertex + Vector3(1, 2, 3));
.vertexContainer:ClearVertices();
.vertexContainer:RemoveVertex(spline.vertexContainer:size());
```
