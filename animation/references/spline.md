# Spline, White Box Component, White Box Collider Component, Adding Components To An Entity

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Spline; White Box component; White Box Collider component; Adding Components to an Entity.

## Spline

### Spline

****

| --- |
| This feature is in [preview] release and is subject to change. |

Within Lumberyard Editor, the **Spline** component is what you use to draw lines and curves,

A spline is simply a curve running through two or more designated points. That comes in handy when you want entities to travel along a spline — following a road or a river, for instance.

**Topics**
+ [Spline Properties](#component-spline-properties)
+ [Working with Spline Components](#working-with-spline-component)
+ [EBus Request Bus Interface](#component-spline-ebus-request)

### Spline Properties

![[Example Spline component with the Component Mode option.]]

These are the properties of the **Spline** component.

****

| Name | Description |
| --- | --- |
| Visible | Keeps the component on screen in the viewport at all times, whether or not the entity is selected. |
| Spline Type | Which interpolation method runs between vertices. These spline types are supported by the component: [[See the AWS documentation website for more details]] |
| Closed | Sets whether the spline runs as a closed loop or an open one. |
| Granularity | Available only for the Bézier and Catmull-Rom spline types. The count of steps making up each segment of the spline. A step is one of the many short lines strung together to approximate the curve's shape. A segment is the stretch of spline lying between two vertices. |
| Knot Parameterization | Available only for the Catmull-Rom spline type. Tunes the curvature and smoothness of the spline. Give a value to drive the parameterization.  A value of `0` yields a standard Catmull-Rom spline. A value of `1` yields a chordal Catmull-Rom spline.  For further detail, see [Knot Parameterization examples](#knot-paramterization-example). |
| **Edit** | Pick **Edit** and the component becomes locked for editing. For further detail, see [Editing Components in the Viewport](edit-mode-for-components.md). |

Out of the box, a **Spline** component starts with four vertices evenly spaced in a straight line. Those vertex positions are kept in the entity's local space.

![[Default Spline component with the linear type.]]

### Working with Spline Components

Each vertex can be moved along any axis within the entity's local space. A vertex carries a planar, a linear, and a surface manipulator; taken together these go by the name *translation manipulator*, which you use to reposition the vertices.

**To change the vertex positions for a spline**

1. Do one of the following:
   + Within the viewport, double-click the spline.
   + Within the **Entity Inspector**, choose **Edit**. For further detail, see [Editing Components in the Viewport](edit-mode-for-components.md).

1.  Do one of the following:
   + Pick a vertex on the component, then drag a blue, green, or red arrow (the linear manipulator) or a hollow blue, green, or red square (the planar manipulator) to wherever you want it.
   + Pick a vertex on the component and drag the yellow point (the surface manipulator) to move it.

**Note**
The manipulators honor whatever grid snap setting you choose on the Lumberyard Editor toolbar. For further detail, see [Using the Top Toolbar](lumberyard-editor-toolbars.md).

![[Select a vertex and a translation manipulator appears in the Spline component.]]

**Note**
The manipulators work properly on a scaled entity, but the scaling has to be uniform so that x, y, and z all match (for example, `2.0`, `2,0`, `2.0`). Uniform scaling is recommended for any entity carrying a **Spline** component.

Multiple vertices can be selected as well.

**To select multiple vertices on a spline**
+ Hold **Ctrl** and pick the vertices. Picked vertices turn yellow.
![[Select and move multiple vertices.]]
**Note**
For now, drawing a box around vertices to select them by clicking and dragging is not supported.

A vertex can also be snapped to a different spot on the terrain.

**To snap a vertex to another position**

1. Pick a vertex.

1. Hold **Shift+Ctrl** and click somewhere else on the terrain. The vertex jumps to that spot.

Vertices can also be added to the spline.

**To add a vertex to a spline**

1. Hover over a line and hold **Ctrl**. A preview shows where the vertex would go.
![[A green point appears where you can add a vertex to the Spline component.]]

1. Click to drop the vertex onto the spline.
![[Click to add a vertex to the spline. A translation manipulator appears where you add the vertex.]]

Vertices can also be removed from the spline.

**To delete a vertex from the spline**

1. Hold **Alt** and hover on a vertex. It turns gray.
![[Select the vertex to delete. The vertex color turns gray.]]

1. Click the gray vertex to remove it. Alternatively, pick a vertex and press **Delete**.
**Note**
A Linear or Bézier spline needs at least two vertices. A Catmull-Rom spline needs at least four.
![[The deleted vertex is removed from the spline.]]

Switch the spline type and the component redraws itself to match the new interpolation method.

**Example Bézier**

![[The linear spline changes to a Bézier spline.]]

**Example Catmull-Rom**

![[The linear spline changes to a Catmull-Rom spline.]]

**Note**
On a Catmull-Rom spline, the first and last vertices serve only as control points and do not lie on the curve itself. A proper Catmull-Rom spline needs at least four vertices; with fewer than four it will not render.

The examples that follow demonstrate how a Catmull-Rom spline shifts as you tune the **Knot Parameterization** property.

**Example Knot Parameterization = 0**

![[Knot Parameterization value is 0 for the Catmull-Rom spline.]]

**Example Knot Parameterization =1**

![[Knot Parameterization value is 1 for the Catmull-Rom spline.]]

**Example Linear and Bézier Splines**
The examples below show linear and Bézier splines sharing the same vertices, each drawn as both an open and a closed loop.

![[Example open and closed Linear and Bézier splines.]]

### EBus Request Bus Interface

The request functions below pair with the `SplineComponentRequestBus` EBus interface so your game's other components can communicate. The **Spline** component additionally relies on `VertexContainer` functions. For further detail, see [Vertex Containers](component-vertex-container.md).

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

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

posSplineQueryResult.splineAddress
posSplineQueryResult.splineAddress.segmentIndex
posSplineQueryResult.splineAddress.segmentFraction
posSplineQueryResult.distanceSq

-- GetNearestAddressRay
local raySplineQueryResult = spline:GetNearestAddressRay(Vector3(10, -1, 0), Vector3(0, -1, 0));
raySplineQueryResult.splineAddress.segmentIndex
raySplineQueryResult.splineAddress.segmentFraction
raySplineQueryResult.distanceSq
raySplineQueryResult.rayDistance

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

local aabb = spline:GetAabb(Transform:CreateIdentity());

local closed = spline:IsClosed();
local firstVertex = spline.vertexContainer[1];
local lastVertex = spline.vertexContainer[spline.vertexContainer:Size()];

-- Attention: You can use the bus interface directly, but here (at the moment at least) indexing will start from 0, not 1 as is the norm in Lua. Instead, you should use the functions directly on the VertexContainer, listed below
SplineComponentRequestBus.Event.AddVertex(self.entityId, lastVertex + Vector3(1, 2, 3));
SplineComponentRequestBus.Event.UpdateVertex(self.entityId, 0, firstVertex + Vector3(1, 2, 3));
SplineComponentRequestBus.Event.InsertVertex(self.entityId, spline.vertexContainer:Size() - 1, lastVertex + Vector3(1, 2, 3));
SplineComponentRequestBus.Event.ClearVertices(self.entityId);
SplineComponentRequestBus.Event.RemoveVertex(self.entityId, spline.vertexContainer:Size() - 1);

-- Prefer these functions - indexing will start from 1
spline.vertexContainer:AddVertex(lastVertex + Vector3(1, 2, 3));
spline.vertexContainer:UpdateVertex(1, firstVertex + Vector3(1, 2, 3));
spline.vertexContainer:InsertVertex(spline.vertexContainer:Size(), lastVertex + Vector3(1, 2, 3));
spline.vertexContainer:ClearVertices();
spline.vertexContainer:RemoveVertex(spline.vertexContainer:Size());
```

## White Box component

### White Box component

| --- |
| This feature is an [experimental] release and is subject to change.  |

The **White Box** component gives you a way to block out 3D proxy meshes right in Lumberyard Editor. Drop a **White Box** component on an entity, pick a primitive shape to serve as the basis of your proxy mesh, then switch into edit mode to reach the tools for rapidly roughing out a mesh for the entity.

Because it's built as a component, **White Box** lets you produce well-defined entities that, inside Lumberyard Editor, faithfully stand in for how big the final production entity is, what it looks like, and what it does, all before you sink time and effort into modeling finished assets. Meshes built with **White Box** can be written to disk as white box mesh assets (`.wbm`) and reused across other **White Box** components. They can also be exported to `.obj` files for use as a template in a third-party 3D modeling application to build final production assets.

**Topics**
+ [White Box properties](#component-white-box-properties)
+ [White Box edit mode](#component-white-box-edit-mode)

### White Box properties

****Default Shape****
The white box mesh's default primitive shape. From the list you pick a primitive shape, or opt to load a saved white box mesh (`.wbm`) asset. A default primitive measures one meter in world space.

**White Box default shapes:**
+ **Cube**
+ **Tetrahedron**
+ **Icosahedron**
+ **Cylinder**
+ **Sphere**
+ **Custom Mesh Asset**
Choosing **Custom Mesh Asset** brings up a **Mesh Asset** file field in the component interface beneath **Default Shape**, which you use to select a saved white box mesh (`.wbm`) asset.

****Save as asset****
Write the proxy mesh out to a white box mesh (`.wbm`) asset. The saved (`.wbm`) asset can be loaded into other **White Box** components. The `.wbm` file behaves like an instance, so any edit you make to the mesh propagates to every **White Box** component using that `.wbm` file.

****Tint****
Choose a tint color for the white box mesh. Click the swatch to bring up a color picker, or type comma-separated red, blue, and green 8-bit values into the field to set a tint color for the **White Box** component.

****Use Texture****
Switch on **Use Texture** to put a checkerboard texture on the white box mesh. Each square measures half a meter, and the texture projects onto the mesh's local X, Y, and Z axes. That keeps an easy size reference for the proxy mesh no matter how the entity is oriented in the level.

****Visible****
Switch on **Visible** to keep the white box mesh visible at runtime. When you're using White Box to build custom invisible collision meshes, turn off the **Visible** property to hide the mesh at runtime.

****Edit****
Click this button to enter edit mode and reshape the white box mesh. For details on editing the mesh, see [White Box edit mode](#component-white-box-edit-mode). The same button (now labeled **Done**) takes you back out of edit mode.

****Export****
Send the mesh out to a `.obj` file. That `.obj` file can be opened in a 3D modeling application and used as a template for building the entity's production mesh asset.

### White Box edit mode

Edit mode lets you block out entity meshes quickly in Lumberyard Editor: select and drag the white box mesh's faces, edges, and vertices. Begin by putting a **White Box** component on an entity, picking a default primitive shape from the **White Box** component interface, then clicking **Edit** to drop into edit mode.

### Move

****Move polygon****

1. Hover over a polygon.

1. Hold the left mouse button.

1. Drag the polygon along its normal.

**Move edge**

1. Hover over an edge.

1. Hold the left mouse button.

1. Drag the edge.

**Move vertex**

1. Hover over a vertex. The vertex will highlight.

1. Hold the left mouse button.

1. Drag the vertex along the edge guides.

### Scale

****Scale polygon****

1. Select (left click) a polygon.

1. Hover over one of the polygon's vertices.

1. Hold the left mouse button.

1. Drag the vertex toward or away from the center of the selected polygon.

****Scale edge****

1. Select (left click) an edge.

1. Hover over one of the edge's vertices.

1. Hold the left mouse button.

1. Drag the vertex along the length of the selected edge.

****Non-uniform scale edge****

1. Select (left click) an edge.

1. Hover over one of the edge's vertices.

1. Hold **Alt** and drag the vertex along the length of the selected edge.

### Extrude

****Extrude polygon****

1. Hover over a polygon.

1. Hold **Ctrl** and left mouse button.

1. Drag the polygon along its normal.

****Extrude edge****

1. Hover over an edge.

1. Hold **Ctrl** and left mouse button.

1. Drag the edge.

****Extrude scale****

1. Select (left click) a polygon.

1. Hover over one of the polygon's vertices.

1. Hold **Ctrl** and left mouse button.

1. Drag the vertex toward or away from the center of the selected polygon to scale.

1. Hover over the selected polygon.

1. Hold the left mouse button.

1. Drag the polygon along its normal.

### Flip edge

****Flip edge****

1. Hold **Ctrl + Shift** to show hidden edges.

1. Right click on a hidden edge to flip its orientation.

### Hide/Show edge

****Hide an edge****

1. Select (left click) an edge.

1. Press **H**.

****Show edge****

1. Hold **Ctrl** and **Shift** to show edges.

1. Select (left click) an edge to unhide it.

### Hide/Show vertex

****Hide a vertex****

1. Select (left click) a vertex.

1. Press **H**.

****Show vertex****

1. Hold **Ctrl** and **Shift** to show hidden vertices.

1. Select (left click) a vertex to unhide it.

## White Box Collider component

### White Box Collider component

| --- |
| This feature is an [experimental] release and is subject to change.  |

To turn on collision for white box meshes in Lumberyard, add the **White Box Collider** component to an entity that already carries a **White Box** component mesh. The **White Box Collider** component works with collision layers and physics materials. It can be used on static and kinematic white box meshes alike. The component treats the white box mesh itself as the collision surface. In contrast to the **PhysX Collider** component, you don't have to specify a collision shape or supply a PhysX mesh asset.

Above, the animation shows a static **White Box** component carrying the **White Box Collider**. Edits to the **White Box** component can have their collision verified on the spot.

Above, the animation shows a door that was modeled in White Box and driven by a script. Note that editing the **White Box** component makes the **White Box Collider** component register the mesh changes automatically. Those changes are then ready to test immediately.

### White Box Collider properties

****Collision Layer****
The collision layer assigned to this collider. See [Collision Layers](physx-configuration-collision-layers.md) for more.

****Collides With****
The collision group holding the layers this collider collides against. See [Collision Groups](physx-configuration-collision-groups.md) for more.

****Physics Material - Library****
Choose the physics material library for this collider.

****Physics Material - Mesh Surfaces****
Pick a material out of the physics material library for this collider. That material applies across the whole white box entity.

****Tag****
Assign a tag to this collider. Tags let you quickly pick out components from script or code.

****Body Type****
Pick **Static** for entities that don't move. Pick **Kinematic** for animated entities.
The White Box collider has to be set to **Static** to interact with the **PhysX Character Controller**.

## Adding Components to an Entity

### Adding Components to an Entity

Once an entity exists, you're free to add components onto it.

**To add a component to an entity**

1. In the **Entity Inspector**, click **Add Component**, or right-click and choose **Add Component**.

1. Components fall into categories like **Animation**, **Camera**, and **Gameplay**. To track down a particular component fast, type its name into the search bar at the top of the component list.
**Note**
Hover over a component name to see a description of it.

1. Select the component.

1. Specify your settings for the component.

1. When you add a component that depends on another to work, the **Entity Inspector** shows the following message.

As an example, the **Ragdoll** component additionally needs the **Skinned Mesh** component. Click **Add Required Component** and pick the component it needs.
**Note**
A component must have its required dependencies present to show up in game mode. The **Entity Inspector** raises a warning in these cases:
Incompatibilities exist between components
A component is missing a required component
A component is a duplicate
You have to clear up the problem before the component can be used on the entity. If you don't, the component stays disabled.
