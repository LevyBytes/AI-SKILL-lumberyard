# Spline: Spline, White Box Component, White Box Collider Component, Adding Components To An Entity, Overview, Spline, Spline Properties

<a id="source-spline-white-box-component-white-box-collider-component-adding-components-to-an-entity"></a> <a id="source-overview"></a> <a id="source-spline"></a> <a id="source-spline-1"></a> <a id="source-spline-properties"></a>

****

| --- |
| This feature is in [preview] release and is subject to change. |

Within Lumberyard Editor, the **Spline** component is what you use to draw lines and curves,

A spline is simply a curve running through two or more designated points. That comes in handy when you want entities to travel along a spline — following a road or a river, for instance.

**Topics**
+ [Spline Properties](properties.md)
+ [Working with Spline Components](working-with-spline-components.md)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md#component-spline-ebus-request)

### Spline Properties

Illustration: Example Spline component with the Component Mode option. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).

These are the properties of the **Spline** component.

****

| Name | Description |
| --- | --- |
| Visible | Keeps the component on screen in the viewport at all times, whether or not the entity is selected. |
| Spline Type | Which interpolation method runs between vertices. These spline types are supported by the component: [[See the AWS documentation website for more details]] |
| Closed | Sets whether the spline runs as a closed loop or an open one. |
| Granularity | Available only for the Bézier and Catmull-Rom spline types. The count of steps making up each segment of the spline. A step is one of the many short lines strung together to approximate the curve's shape. A segment is the stretch of spline lying between two vertices. |
| Knot Parameterization | Available only for the Catmull-Rom spline type. Tunes the curvature and smoothness of the spline. Give a value to drive the parameterization.  A value of `0` yields a standard Catmull-Rom spline. A value of `1` yields a chordal Catmull-Rom spline.  For further detail, see [Knot Parameterization examples](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md#knot-paramterization-example). |
| **Edit** | Pick **Edit** and the component becomes locked for editing. For further detail, see [Editing Components in the Viewport](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/edit-mode-for-components.md). |

Out of the box, a **Spline** component starts with four vertices evenly spaced in a straight line. Those vertex positions are kept in the entity's local space.

Illustration: Default Spline component with the linear type. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-spline.md)).
