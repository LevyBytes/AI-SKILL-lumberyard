# Polygon Prism Shape, Portal, Sky Highlight

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Polygon Prism Shape; Portal; Sky Highlight.

## Polygon Prism Shape

### Polygon Prism Shape

****

| --- |
| This feature is in [preview] release and is subject to change.  |

The **Polygon Prism Shape** component lets you mark out a volume. Picture a right polygonal prism: a three-dimensional prism whose two translated polygons are joined by rectangles. One polygon plus a height property defines the **Polygon Prism Shape** component. Every vertex rests on the local plane where z = `0`. The polygon lives in the entity's xy-plane, and all vertices stay in the entity's local space. Pair the **Polygon Prism Shape** component with the **[Trigger Area](component-triggerarea.md)** component to give the trigger area bounds a volume.

**Note**
Only simple polygons are supported by the **Polygon Prism Shape** component. Its sides can't self-intersect, and parallelogram sides aren't allowed.

**Contents**
+ [Polygon Prism Shape Component Properties](#component-polygon-prism-properties)
+ [Working with Polygon Prism Components](#working-with-polygon-prism-components)
+ [EBus Request Bus Interface](#component-polygon-prism-ebus-request)
  + [Example Polygon Prism Component EBus Request](#component-polygon-prism-ebus-request-component-example)

### Polygon Prism Shape Component Properties

![[The Polygon Prism Shape component properties in Lumberyard Editor.]]

These are the properties on the **Polygon Prism Shape** component.

****

| Name | Description |
| --- | --- |
| Visible | The component stays visible in the viewport whether or not the entity is selected. |
| Game View | Renders the shape during game mode in Lumberyard Editor. Press **Ctrl + G** to enter game mode. |
| **Shape Color** | Sets which color renders the shape. |
| Height | The polygon prism shape's height, in meters. |
| **Edit** | Choose Edit and the component locks for editing. For more information, see [Editing Components in the Viewport](edit-mode-for-components.md). |

Out of the box, adding the **Polygon Prism Shape** component to an entity gives the component four vertices.

![[Default Polygon Prism Shape component with four vertices.]]

### Working with Polygon Prism Components

Every vertex carries one planar and two linear manipulators, together known as the *translation manipulator*. You move vertices with that translation manipulator, which keeps a vertex's motion confined to the xy-plane. There's no surface manipulator since every vertex has to share one plane. The polygon's z-position in local space can't be altered.

**To change the vertex positions**
+  Do one of the following:
  + Within the **Polygon Prism Shape** component property window, edit the vertex values directly.
  + Pick a vertex, then on the translation manipulator drag its green or red arrow to wherever you want.

![[Select a vertex and a translation manipulator appears.]]

**Note**
The manipulators obey the grid snap setting you set up in the Lumberyard Editor toolbar.

The blue arrow at the center of the volume changes the height.

**To change the height of the polygon prism**
+ Pull on the blue arrow and the polygon prism's height shifts with it.

![[Change the height of the polygon prism.]]

**Note**
A scaled entity keeps its manipulators behaving correctly, but the scaling has to be uniform so the x, y, and z values are equal.

**To select multiple vertices**
+ Hold **Shift** while you click the vertices you want; the ones you pick turn yellow.
![[Select multiple vertices for the polygon prism.]]

**Note**
For now, you can't drag a selection box around the vertices to pick them.

A vertex can also snap to another spot on the terrain.

**To snap a vertex to another position**

1. Select a vertex.

1. While holding **Shift+Ctrl**, click somewhere else on the terrain, and the vertex jumps to that spot.

You can add vertices to the polygon prism as well.

**To add a vertex to the polygon prism**

1. Rest the cursor over a line while holding **Ctrl**, and a preview marks where a vertex would land.
![[Add vertices to the polygon prism.]]

1. A click drops the new vertex onto the polygon prism.
![[A yellow box appears when you add the vertex to the polygon prism.]]

You can delete vertices from the polygon prism as well.

**To delete a vertex from a polygon prism**

1. With **Alt** held down, rest the cursor over a vertex and it shades gray.
![[Delete a vertex from the polygon prism.]]

1. Clicking that vertex removes it from the polygon prism. Selecting a vertex and pressing **Delete** works too.
![[The vertex is removed from the polygon prism.]]

### EBus Request Bus Interface

Talk to other components in your game with these request functions on the `PolygonPrismShapeComponentRequestBus` EBus interface. The **Polygon Prism Shape** component also relies on `VertexContainer` functions. For more information, see [Vertex Containers](component-vertex-container.md).

For more on working with the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

****

| Request Name | Description | Parameters | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetPolygonPrism | Returns a constant pointer to the underlying polygon prism shape data. | None | AZ::ConstPolygonPrismPtr | Yes |
| SetHeight | Sets the height of the polygon prism shape. | HeightDefault value: `1.0`Min: `0.0`Max: N/A | None | Yes |

### Example Polygon Prism Component EBus Request

This script puts the request bus interface to use.

```
-- PolygonPrism Interface

local polygonPrism = PolygonPrismShapeComponentRequestBus.Event.GetPolygonPrism(self.entityId);

polygonPrism.height
polygonPrism.vertexContainer:Size()
polygonPrism.vertexContainer[1]

PolygonPrismShapeComponentRequestBus.Event.SetHeight(self.entityId, 5.0);

-- VertexContainer interface
local firstVertex = spline.vertexContainer[1];
local lastVertex = spline.vertexContainer[spline.vertexContainer:Size()];

-- Attention: You can use the bus interface directly, but here (at the moment at least) indexing will start from 0, not 1 as is the norm in Lua. Instead, you should use the functions directly on the VertexContainer, listed below
PolygonPrismShapeComponentRequestBus.Event.AddVertex(self.entityId, Vector2(10, 10));
PolygonPrismShapeComponentRequestBus.Event.UpdateVertex(self.entityId, 0, firstVertex + Vector2(5, 5));
PolygonPrismShapeComponentRequestBus.Event.InsertVertex(self.entityId, spline.vertexContainer:Size() - 1, lastVertex);
PolygonPrismShapeComponentRequestBus.Event.ClearVertices(self.entityId);
PolygonPrismShapeComponentRequestBus.Event.RemoveVertex(self.entityId, spline.vertexContainer:Size() - 1);

-- Prefer these functions - indexing will start from 1
polygonPrism.vertexContainer:AddVertex(lastVertex + Vector2(5, 5));
polygonPrism.vertexContainer:UpdateVertex(1, firstVertex + Vector2(10, 10));
polygonPrism.vertexContainer:InsertVertex(polygonPrism.vertexContainer:Size(), lastVertex + Vector2(2, 2));
polygonPrism.vertexContainer:Clear();
polygonPrism.vertexContainer:RemoveVertex(polygonPrism.vertexContainer:Size());
```

## Portal

### Portal

****

| --- |
| This feature is in [preview] release and is subject to change.  |

The **Portal** component teams up with the **[VisArea](component-vis-area.md)** component to build efficient indoor areas. Portals mark the spots where you can peer out of a visible area and see past it, like windows or doors set between visible areas.

For the **Portal** component to work, its volume has to overlap two or more visible areas.

**Note**
The **[OccluderArea](component-occluder-area.md)**, **[Portal](#component-portal)**, and **[VisArea](component-vis-area.md)** components can't be changed at runtime.

**Topics**
+ [Portal Component Properties](#component-portal-properties)
+ [Portal Component Examples](#component-portal-examples)

### Portal Component Properties

![[The Portal component properties in Lumberyard Editor.]]

These are the properties on the **Portal** component.

****

| Name | Description |
| --- | --- |
| **Height** | The portal's height. |
| **DisplayFilled** | Shows the portal as a filled volume in the Lumberyard Editor viewport. |
| **AffectedBySun** | Sets whether the sun affects objects inside the portal. |
| **ViewDistRatio** | A multiplier governing how far out the portal renders. |
| **SkyOnly** | Renders the skybox alone beyond the portal. |
| **OceanIsVisible** | Renders the ocean beyond the portal. |
| **UseDeepness** | Handles the portal as an object with a volume rather than a plane.  Set to `false` and the portal drops its volume, behaving like a plane spanning the four floor points. |
| **DoubleSide** | Lets cameras see through the portal from either side. Set to `false` and the portal works from one side only. |
| **LightBlending** | Sets whether light blends between connected visible areas. |
| **LightBlendValue** | How much light blends between connected visible areas. |
| **Vertices** | The vertices marking out the portal's floor. |
| **Edit** | Choose Edit and the component locks for editing. For more information, see [Editing Components in the Viewport](edit-mode-for-components.md). |

### Portal Component Examples

**Example 1**
In these examples, two boxes sit inside several visible areas. The green portals join those visible areas, letting you see from one to another. Because **AffectedBySun** is on, the boxes inside the visible areas cast shadows.

![[Two Portal components connecting multiple VisArea components.]]

**Example 2**
Here the portal shows how you can see between two visible areas. Even with the boxes in separate visible areas, the portal opens a window between them so both boxes are visible.

![[Portal component creates a window between two visible areas.]]

**Example 3**
Here you view the portal at an angle. The box in the other visible area stays hidden because no portal lies along that line of sight.

![[Portal doesn't render objects that aren't in the line of sight.]]

**Example 4**
Here you can spot a box through a different portal, yet with **DoubleSide** turned off the portal works from one side only.

![[Portal component with DoubleSide option disabled.]]

**Example 5**
Here, stepping through the portal and looking back, you can see the other visible areas but not the boxes within them. Portals not connected to the visible area you're standing in can't be seen through.

![[Visible areas must be connected with a Portal component to view between them.]]

## Sky Highlight

### Sky Highlight

****

| --- |
| This is a [preview] feature whose behavior may still change. |

The **Sky Highlight** component produces big flashes of light across the sky. Pair it with the **[Lightning](component-lightning.md)** component to mimic the sky brightening when a lightning bolt strikes.

The **Sky Highlight** component is only available once the Lightning Arc gem is enabled. For more information, see [Lightning Arc Gem](gems-system-gem-lightning-arc.md).

**Note**
Although a level can hold several **Sky Highlight** components on its entities, only one of them is used at a time. Whichever **Sky Highlight** component activates last wins, and that is the one Lumberyard renders.

**Example**
Below is a sky highlight effect off in the distance.

![[Add the Sky Highlight component to your entity to enable flashes of light in the sky, such lightning.]]

**Contents**
+ [Sky Highlight Component Properties](#component-sky-highlight-properties)
+ [EBus Request Bus Interface](#component-sky-highlight-ebus-request)
  + [Enable](#sky-highlight-ebus-enabled)
  + [Disable](#sky-highlight-ebus-disable)
  + [Toggle](#sky-highlight-ebus-toggle)
  + [IsEnabled](#sky-highlight-ebus-is-enabled)
  + [SetColor](#sky-highlight-ebus-set-color)
  + [GetColor](#sky-highlight-ebus-get-color)
  + [SetColorMultiplier](#sky-highlight-ebus-set-color-multiplier)
  + [GetColorMultiplier](#sky-highlight-ebus-get-color-multiplier)
  + [SetVerticalOffset](#sky-highlight-ebus-set-vertical-offset)
  + [GetVerticalOffset](#sky-highlight-ebus-get-vertical-offset)
  + [SetSize](#sky-highlight-ebus-set-size)
  + [GetSize](#sky-highlight-ebus-get-size)
  + [Notification Bus Example Script](#sky-highlight-notification-bus-example-script)

### Sky Highlight Component Properties

**Enabled**
The sky highlight effect draws as soon as the entity activates.
Default value: `True`

**Color**
The sky highlight effect's color, which defaults to a pale blue.
Default value: `204`, `204`, `255`

**Color Multiplier**
A multiplier applied to the color. Use it to tune the color's intensity at run time.
Default value: `1`
Valid values: `0` to `100`

**Vertical Offset**
Shifts the height at which the sky highlight renders. Set a value to draw the sky highlight above or below the entity's transform.
Default value: `0`
Valid values: `0` to `100`

**Size**
The sky highlight effect's size.
Default value: `10`
Valid values: `0` to `100`

### EBus Request Bus Interface

This EBus lets you talk to an entity that has a **Sky Highlight** component attached. It is available both at game run time and during editing, and you can reach it from C++, Lua, and the **Script Canvas** editor.

For more information about using the event bus (EBus) interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### Enable

Turns the sky highlight effect on.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### Disable

Turns the sky highlight effect off.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### Toggle

Flips the sky highlight effect between on and off.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### IsEnabled

Reports whether the sky highlight effect is on.

**Parameters**
None

**Return**
Type: Boolean

**Scriptable**
Yes

### SetColor

Assigns the sky highlight's color.

This value feeds into the **Color Multiplier** parameter to compute the final sky highlight color.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### GetColor

Reads back the sky highlight's color.

**Note**
The **Color Multiplier** parameter has no effect on this value.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### SetColorMultiplier

Assigns the sky highlight's color multiplier.

This value feeds into the **Color** parameter to compute the final sky highlight color.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### GetColorMultiplier

Reads back the sky highlight's color multiplier.

**Parameters**
None

**Return**
None

**Scriptable**
Yes

### SetVerticalOffset

Assigns how far along the global z-axis the sky highlight effect is offset from the entity's transform.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetVerticalOffset

Reads back the sky highlight's vertical offset.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### SetSize

Assigns the sky highlight's size.

**Parameters**
Type: Float

**Return**
None

**Scriptable**
Yes

### GetSize

Reads back the sky highlight's size.

**Parameters**
None

**Return**
Type: Float

**Scriptable**
Yes

### Notification Bus Example Script

```
function example:OnActivate()
    SkyHighlightComponentRequestBus.Event.Toggle(self.entityId)
    SkyHighlightComponentRequestBus.Event.SetColorMultiplier(self.entityId, 10)
end
```
