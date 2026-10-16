# Polygon Prism Shape: Working with Polygon Prism Components, EBus Request Bus Interface

<a id="source-working-with-polygon-prism-components"></a> <a id="source-ebus-request-bus-interface"></a>

Every vertex carries one planar and two linear manipulators, together known as the *translation manipulator*. You move vertices with that translation manipulator, which keeps a vertex's motion confined to the xy-plane. There's no surface manipulator since every vertex has to share one plane. The polygon's z-position in local space can't be altered.

**To change the vertex positions**
+  Do one of the following:
  + Within the **Polygon Prism Shape** component property window, edit the vertex values directly.
  + Pick a vertex, then on the translation manipulator drag its green or red arrow to wherever you want.

Illustration: Select a vertex and a translation manipulator appears. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md)).

**Note**
The manipulators obey the grid snap setting you set up in the Lumberyard Editor toolbar.

The blue arrow at the center of the volume changes the height.

**To change the height of the polygon prism**
+ Pull on the blue arrow and the polygon prism's height shifts with it.

Illustration: Change the height of the polygon prism. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md)).

**Note**
A scaled entity keeps its manipulators behaving correctly, but the scaling has to be uniform so the x, y, and z values are equal.

**To select multiple vertices**
+ Hold **Shift** while you click the vertices you want; the ones you pick turn yellow.
Illustration: Select multiple vertices for the polygon prism. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md)).

**Note**
For now, you can't drag a selection box around the vertices to pick them.

A vertex can also snap to another spot on the terrain.

**To snap a vertex to another position**

1. Select a vertex.

1. While holding **Shift+Ctrl**, click somewhere else on the terrain, and the vertex jumps to that spot.

You can add vertices to the polygon prism as well.

**To add a vertex to the polygon prism**

1. Rest the cursor over a line while holding **Ctrl**, and a preview marks where a vertex would land.
Illustration: Add vertices to the polygon prism. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md)).

1. A click drops the new vertex onto the polygon prism.
Illustration: A yellow box appears when you add the vertex to the polygon prism. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md)).

You can delete vertices from the polygon prism as well.

**To delete a vertex from a polygon prism**

1. With **Alt** held down, rest the cursor over a vertex and it shades gray.
Illustration: Delete a vertex from the polygon prism. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md)).

1. Clicking that vertex removes it from the polygon prism. Selecting a vertex and pressing **Delete** works too.
Illustration: The vertex is removed from the polygon prism. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md)).

### EBus Request Bus Interface

Talk to other components in your game with these request functions on the `PolygonPrismShapeComponentRequestBus` EBus interface. The **Polygon Prism Shape** component also relies on `VertexContainer` functions. For more information, see [Vertex Containers](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-vertex-container.md).

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetPolygonPrism | Returns a constant pointer to the underlying polygon prism shape data. | None | AZ::ConstPolygonPrismPtr | Yes |
| SetHeight | Sets the height of the polygon prism shape. | HeightDefault value: `1.0`Min: `0.0`Max: N/A | None | Yes |


Prerequisites: [owning Polygon Prism Shape context](component-properties.md).
