# Using Manipulators

<a id="source-using-manipulators-navigation-area-navigation-seed-occluderarea"></a> <a id="source-overview"></a> <a id="source-using-manipulators"></a> <a id="source-using-manipulators-1"></a> <a id="source-general-case-manipulators"></a> <a id="source-special-case-manipulators"></a> <a id="source-advanced-use-case-manipulators"></a> <a id="source-manipulator-appearance"></a>

****

| --- |
| This feature is in [preview] release and is subject to change. |

Manipulators let you tweak certain component properties straight in the viewport instead of going through the component's property window. They make it easier to picture and dial in the outcome you're after for your components. As one example, on a **[Spline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)** component you can add, move, and remove vertices to shape exactly the curve your level needs.

Out of the box, manipulator support is built into some components. When you write your own components, you can wire up manipulator support by hand as well. See [Editing Components in the Viewport](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/edit-mode-for-components.md) for details.

**Topics**
+ [General Case Manipulators](general-case-manipulators.md)
+ [Special Case Manipulators](general-case-manipulators.md)
+ [Advanced Use Case Manipulators](general-case-manipulators.md)
+ [Manipulator Appearance](general-case-manipulators.md)
+ [Creating New Manipulators](creating-new-manipulators.md)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-manipulators-using.md#component-manipulators-ebus-requestbus)

### General Case Manipulators

What follows are the general case manipulators.

**Linear Manipulator**
Shifts an object's position along a single axis.

**Planar Manipulator**
Shifts an object's position across a plane, meaning two axes, such as XY, YZ, or XZ.

**Surface Manipulator**
Shifts the object's position across the terrain.

**Translation Manipulator**
A composite manipulator that bundles several linear and planar manipulators (according to which axes are defined) along with an optional surface manipulator.

**Selection Manipulator**
Moves nothing, but offers an interface for detecting when a part of a component is clicked.

### Special Case Manipulators

The special case manipulators below show up only on the components they apply to.

**Line Segment Selection Manipulator**
Works out where along a line segment the mouse is hovering so a new point can be inserted.

**Spline Selection Manipulator**
Works out where along a spline the mouse is hovering so a new point can be inserted.

### Advanced Use Case Manipulators

You can build a more streamlined editing flow by setting up a system that drives manipulators across components that share similar needs.

For instance, the vertex positions of these components can all be edited in the viewport.
+ **[OccluderArea](../../../rendering/occluder-area.md)**
+ **[Polygon Prism Shape](../../../components/shapes-and-splines/polygon-prism-shape/component-properties.md)**
+ **[Portal](../../../rendering/portal.md)**
+ **[Spline](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)**
+ **[VisArea](../../../rendering/vis-area.md)**

`EditorVertexSelection` shows how a single component can wrap up manipulator behavior that many components reuse – here, every component that needs vertex editing.

The core classes tied to `EditorVertexSelection` are as follows.
+ `HoverSelection` (Spline and LineSegment variants)
+ `VertexContainerInterface`
+ `VariableVertices`
+ `FixedVertices` (for when selection and editing of vertices is allowed, but vertices cannot be added or removed)
+ Many other manipulators such as `Translation`, `LineSegmentSelection`, and `SplineSelection`.

### Manipulator Appearance

How a manipulator looks has no bearing on how it behaves. That means any manipulator can adopt any view. The `ManipulatorView` class is what abstracts this. Lumberyard ships a set of ready-made views, including `Line`, `Cylinder`, `Cone`, `Box`, `Quad`, and `Billboard`.

It's up to you which view a given manipulator uses. Every manipulator hands its rendering off to a `ManipulatorView`. The view also refreshes the manipulator's bounds so interaction and picking keep working. To make writing views simpler, `ManipulatorView` offers several helper functions. You're free to skip them and roll your own implementations instead.
