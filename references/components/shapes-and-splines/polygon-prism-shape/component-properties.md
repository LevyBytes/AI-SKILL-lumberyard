# Polygon Prism Shape: Polygon Prism Shape, Portal, Sky Highlight, Overview, Polygon Prism Shape, Polygon Prism Shape Component Properties

<a id="source-polygon-prism-shape-portal-sky-highlight"></a> <a id="source-overview"></a> <a id="source-polygon-prism-shape"></a> <a id="source-polygon-prism-shape-1"></a> <a id="source-polygon-prism-shape-component-properties"></a>

****

| --- |
| This feature is in [preview] release and is subject to change.  |

The **Polygon Prism Shape** component lets you mark out a volume. Picture a right polygonal prism: a three-dimensional prism whose two translated polygons are joined by rectangles. One polygon plus a height property defines the **Polygon Prism Shape** component. Every vertex rests on the local plane where z = `0`. The polygon lives in the entity's xy-plane, and all vertices stay in the entity's local space. Pair the **Polygon Prism Shape** component with the **[Trigger Area](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-triggerarea.md)** component to give the trigger area bounds a volume.

**Note**
Only simple polygons are supported by the **Polygon Prism Shape** component. Its sides can't self-intersect, and parallelogram sides aren't allowed.

**Contents**
+ [Polygon Prism Shape Component Properties](component-properties.md)
+ [Working with Polygon Prism Components](working-with-polygon-prism-components.md)
+ [EBus Request Bus Interface](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md#component-polygon-prism-ebus-request)
  + [Example Polygon Prism Component EBus Request](example-polygon-prism-component-ebus-request.md)

### Polygon Prism Shape Component Properties

Illustration: The Polygon Prism Shape component properties in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md)).

These are the properties on the **Polygon Prism Shape** component.

****

| Name | Description |
| --- | --- |
| Visible | The component stays visible in the viewport whether or not the entity is selected. |
| Game View | Renders the shape during game mode in Lumberyard Editor. Press **Ctrl + G** to enter game mode. |
| **Shape Color** | Sets which color renders the shape. |
| Height | The polygon prism shape's height, in meters. |
| **Edit** | Choose Edit and the component locks for editing. For more information, see [Editing Components in the Viewport](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/edit-mode-for-components.md). |

Out of the box, adding the **Polygon Prism Shape** component to an entity gives the component four vertices.

Illustration: Default Polygon Prism Shape component with four vertices. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-polygon-prism.md)).
