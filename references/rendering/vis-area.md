# VisArea: VisArea, VisArea Component Properties, Vis Area Component Examples

<a id="source-visarea"></a> <a id="source-visarea-1"></a> <a id="source-visarea-component-properties"></a> <a id="source-vis-area-component-examples"></a>

| --- |
| This feature is in [preview] release and is subject to change.  |

A *vis area* (visible area) is a shape object that gives you control over visibility and culling within a scene. While the camera sits inside a visible area, it sees only the other objects that share that area. Use the **VisArea** component to mark out indoor spaces and keep overdraw in check. An object counts as being inside a visible area only when its center lies within it.

You can also attach a **[Portal](portal.md)** component to an entity, which opens windows between visible areas. That lets you build attractive spaces that still render efficiently.

Visible areas behave dynamically only while editing. Altering the **VisArea** component, or moving the entity it's attached to, at runtime leaves the area it defines unchanged. The **VisArea** component also fails to function when spawned as part of a dynamic slice.

For more, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

**Note**
The **[OccluderArea](occluder-area.md)**, **[Portal](portal.md)**, and **[VisArea](vis-area.md)** components cannot be changed at runtime.

**Topics**
+ [VisArea Component Properties](vis-area.md)
+ [Vis Area Component Examples](vis-area.md)

### VisArea Component Properties

The properties on the **VisArea** component are listed below.

| Name | Description |
| --- | --- |
| **Height** | How tall the visible area is. |
| **DisplayFilled** | Shows the visible area as a filled volume within the Lumberyard Editor viewport. |
| **AffectedBySun** | Makes objects within the visible area receive the sun's effect. |
| **ViewDistRatio** | A factor applied to the visible area's view distance while editing. |
| **OceanIsVisible** | Draws the ocean beyond the visible area. |
| **Edit** | Pick **Edit** to lock the component for editing. See [Editing Components in the Viewport](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/edit-mode-for-components.md) for more. |

### Vis Area Component Examples

**Example 1**
This first example shows two boxes, one of them inside the visible area and the other outside. Viewed from outside the area, the inner box can't be seen. Here **DisplayFilled** is turned on, which tints the visible area orange.
The box inside the visible area casts a shadow because **AffectedBySun** is turned on.

**Example 2**
This is the same example but with **DisplayFilled** turned off in the visible area.

**Example 3**
In this next example, the box inside the visible area is visible while the box outside it is not.
The ocean shows within the visible area because **OceanIsVisible** is turned on.

**Example : Non-Planar Legacy Vertices**
Anyone used to the legacy visible areas may expect the legacy visualization. Under the legacy system, raising one vertex of the visible area above the rest makes the legacy visualization render the area incorrectly.
The example below is the legacy visualization of a visible area, with one vertex sitting higher than the others.

**Example : Planar Vertices with VisArea Component**
Below is an example of the **VisArea** component using those same vertices.

That second example is the correct one, because the visible area is the volume on the xy-plane defined by a z-position and a height. That makes it quicker to work out whether an object falls inside the **VisArea** component.

The z-axis position is taken from the lowest point. The height equals the specified height plus the gap between the highest and lowest points. This holds even after transformations are applied. Rotating a visible area about the x- or y-axis can produce volumes that look wrong. Following a transformation, every point is projected down onto the xy-plane.

During conversion of legacy visible areas, Lumberyard fixes this behavior on your behalf. Every point is flattened to be planar, and whatever height difference existed between points is folded into the visible area's height.
