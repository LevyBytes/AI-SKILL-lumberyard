# OccluderArea: OccluderArea, OccluderArea Component Properties, Occluder Area Component Example

<a id="source-occluderarea"></a> <a id="source-occluderarea-1"></a> <a id="source-occluderarea-component-properties"></a> <a id="source-occluder-area-component-example"></a>

****

| --- |
| This feature is in [preview] release and is subject to change. |

With the **OccluderArea** component you can build a custom-shaped occlusion plane out of four vertices. It comes in handy when you'd rather Lumberyard not draw whatever sits behind the **OccluderArea** component. The payoff can be better performance in spots where the automatic occlusion falls short. As an example, with lots of objects tucked behind a wall, an occluder area placed behind that wall keeps those objects from showing.

**Note**
The **[OccluderArea](occluder-area.md)**, **[Portal](portal.md)**, and **[VisArea](vis-area.md)** components can't be changed at runtime.

**Topics**
+ [OccluderArea Component Properties](occluder-area.md)
+ [Occluder Area Component Example](occluder-area.md)

### OccluderArea Component Properties

Illustration: The Occluder Area component properties in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-occluder-area.md)).

These are the properties exposed by the **OccluderArea** component.

****

| Name | Description |
| --- | --- |
| **DisplayFilled** | Draws the occluder area inside the Lumberyard Editor viewport as a solid, filled volume. |
| **CullDistRatio** | Scales the distance at which culling stops taking effect. |
| UseInIndoors | Lets the occluder area function within visible areas. |
| DoubleSide | Sets whether both faces of the occluder area are active. |
| Vertices | The four corner points that lay out the occluder area's shape; an occluder area always uses exactly four. |
| **Edit** | Pick Edit to lock the component for editing. See [Editing Components in the Viewport](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/edit-mode-for-components.md) for more. |

### Occluder Area Component Example

The example below presents two boxes. One sits hidden behind the occluder area, though its shadow remains visible. The other is positioned outside the occluder area and shows on screen as usual.

Illustration: OccluderArea component with two boxes. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-occluder-area.md)).
