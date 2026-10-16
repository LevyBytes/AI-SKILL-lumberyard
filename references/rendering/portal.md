# Portal: Portal, Portal Component Properties, Portal Component Examples

<a id="source-portal"></a> <a id="source-portal-1"></a> <a id="source-portal-component-properties"></a> <a id="source-portal-component-examples"></a>

****

| --- |
| This feature is in [preview] release and is subject to change.  |

The **Portal** component teams up with the **[VisArea](vis-area.md)** component to build efficient indoor areas. Portals mark the spots where you can peer out of a visible area and see past it, like windows or doors set between visible areas.

For the **Portal** component to work, its volume has to overlap two or more visible areas.

**Note**
The **[OccluderArea](occluder-area.md)**, **[Portal](portal.md)**, and **[VisArea](vis-area.md)** components can't be changed at runtime.

**Topics**
+ [Portal Component Properties](portal.md)
+ [Portal Component Examples](portal.md)

### Portal Component Properties

Illustration: The Portal component properties in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-portal.md)).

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
| **Edit** | Choose Edit and the component locks for editing. For more information, see [Editing Components in the Viewport](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/edit-mode-for-components.md). |

### Portal Component Examples

**Example 1**
In these examples, two boxes sit inside several visible areas. The green portals join those visible areas, letting you see from one to another. Because **AffectedBySun** is on, the boxes inside the visible areas cast shadows.

Illustration: Two Portal components connecting multiple VisArea components. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-portal.md)).

**Example 2**
Here the portal shows how you can see between two visible areas. Even with the boxes in separate visible areas, the portal opens a window between them so both boxes are visible.

Illustration: Portal component creates a window between two visible areas. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-portal.md)).

**Example 3**
Here you view the portal at an angle. The box in the other visible area stays hidden because no portal lies along that line of sight.

Illustration: Portal doesn't render objects that aren't in the line of sight. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-portal.md)).

**Example 4**
Here you can spot a box through a different portal, yet with **DoubleSide** turned off the portal works from one side only.

Illustration: Portal component with DoubleSide option disabled. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-portal.md)).

**Example 5**
Here, stepping through the portal and looking back, you can see the other visible areas but not the boxes within them. Portals not connected to the visible area you're standing in can't be seen through.

Illustration: Visible areas must be connected with a Portal component to view between them. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-portal.md)).
