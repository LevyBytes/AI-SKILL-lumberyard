# Spline: Working with Spline Components

<a id="source-working-with-spline-components"></a>

Each vertex can be moved along any axis within the entity's local space. A vertex carries a planar, a linear, and a surface manipulator; taken together these go by the name *translation manipulator*, which you use to reposition the vertices.

**To change the vertex positions for a spline**

1. Do one of the following:
   + Within the viewport, double-click the spline.
   + Within the **Entity Inspector**, choose **Edit**. For further detail, see [Editing Components in the Viewport](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/edit-mode-for-components.md).

1.  Do one of the following:
   + Pick a vertex on the component, then drag a blue, green, or red arrow (the linear manipulator) or a hollow blue, green, or red square (the planar manipulator) to wherever you want it.
   + Pick a vertex on the component and drag the yellow point (the surface manipulator) to move it.

**Note**
The manipulators honor whatever grid snap setting you choose on the Lumberyard Editor toolbar. For further detail, see [Using the Top Toolbar](../../../editor/using-the-top-toolbar.md).

Illustration: Select a vertex and a translation manipulator appears in the Spline component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).

**Note**
The manipulators work properly on a scaled entity, but the scaling has to be uniform so that x, y, and z all match (for example, `2.0`, `2,0`, `2.0`). Uniform scaling is recommended for any entity carrying a **Spline** component.

Multiple vertices can be selected as well.

**To select multiple vertices on a spline**
+ Hold **Ctrl** and pick the vertices. Picked vertices turn yellow.
Illustration: Select and move multiple vertices. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).
**Note**
For now, drawing a box around vertices to select them by clicking and dragging is not supported.

A vertex can also be snapped to a different spot on the terrain.

**To snap a vertex to another position**

1. Pick a vertex.

1. Hold **Shift+Ctrl** and click somewhere else on the terrain. The vertex jumps to that spot.

Vertices can also be added to the spline.

**To add a vertex to a spline**

1. Hover over a line and hold **Ctrl**. A preview shows where the vertex would go.
Illustration: A green point appears where you can add a vertex to the Spline component. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).

1. Click to drop the vertex onto the spline.
Illustration: Click to add a vertex to the spline. A translation manipulator appears where you add the vertex. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).

Vertices can also be removed from the spline.

**To delete a vertex from the spline**

1. Hold **Alt** and hover on a vertex. It turns gray.
Illustration: Select the vertex to delete. The vertex color turns gray. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).

1. Click the gray vertex to remove it. Alternatively, pick a vertex and press **Delete**.
**Note**
A Linear or Bézier spline needs at least two vertices. A Catmull-Rom spline needs at least four.
Illustration: The deleted vertex is removed from the spline. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).

Switch the spline type and the component redraws itself to match the new interpolation method.

**Example Bézier**

Illustration: The linear spline changes to a Bézier spline. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).

**Example Catmull-Rom**

Illustration: The linear spline changes to a Catmull-Rom spline. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).

**Note**
On a Catmull-Rom spline, the first and last vertices serve only as control points and do not lie on the curve itself. A proper Catmull-Rom spline needs at least four vertices; with fewer than four it will not render.

The examples that follow demonstrate how a Catmull-Rom spline shifts as you tune the **Knot Parameterization** property.

**Example Knot Parameterization = 0**

Illustration: Knot Parameterization value is 0 for the Catmull-Rom spline. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).

**Example Knot Parameterization =1**

Illustration: Knot Parameterization value is 1 for the Catmull-Rom spline. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).

**Example Linear and Bézier Splines**
The examples below show linear and Bézier splines sharing the same vertices, each drawn as both an open and a closed loop.

Illustration: Example open and closed Linear and Bézier splines. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).


Prerequisites: [owning Spline context](properties.md).
