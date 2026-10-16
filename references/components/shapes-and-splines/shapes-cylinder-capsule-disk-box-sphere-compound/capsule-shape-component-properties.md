# Shapes

<a id="source-capsule-shape-component-properties"></a> <a id="source-compound-shape-component-properties"></a> <a id="source-cylinder-shape-component-properties"></a> <a id="source-disk-shape-component-properties"></a> <a id="source-sphere-shape-component-properties"></a>

Illustration: The Capsule Shape component properties in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)).

These are the properties on the **Capsule Shape**component.

****

| Name | Description |
| --- | --- |
| Visible | Keeps the component shown in the viewport even when its entity isn't selected. |
| Game View | Draws the shape in game mode. Press **Ctrl + G** to enter game mode. |
| **Shape Color** | Picks the color the shape renders in. |
| Height | The capsule's full end-to-end height, counting the cylinder plus both caps.  When the **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |
| Radius | The capsule's radius. When the **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |

### Compound Shape Component Properties

Illustration: The Compound Shape component properties in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)).

The **Compound Shape** component lets you merge several shapes into one complex object for a physics collider, a trigger shape, or any other shape-based use. Those individual shapes may or may not be children of the entity that holds the **Compound Shape** component.

**Note**
For the shapes to move together with the compound shape, make them child entities.
For the shapes to move on their own, separately from the entity with the compound shape, don't make them child entities.
On EBus (event bus) requests, compound shapes serve the full shape component bus. Each shape you add, though, raises the cost of requests such as `IsPointInside`.

Here are the **Compound Shape** properties.

****

| Name | Description |
| --- | --- |
| Child Shape Entities | Lists the entities and their shapes that form the compound shape. They may or may not be children of the entity holding the compound shape. |

### Cylinder Shape Component Properties

Illustration: The Cylinder Shape component properties in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)).

These are the properties on the **Cylinder Shape** component.

****

| Name | Description |
| --- | --- |
| Visible | Keeps the component shown in the viewport even when its entity isn't selected. |
| Game View | Draws the shape in game mode inside Lumberyard Editor. Press **Ctrl + G** to enter game mode. |
| **Shape Color** | Picks the color the shape renders in. |
| Height | The cylinder's height. When the **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |
| Radius | The cylinder's radius. When the **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |

### Disk Shape Component Properties

Illustration: See the disk shape component properties in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)).

Here are the **Disk Shape** properties.

****

| Name | Description |
| --- | --- |
| Visible | Keeps the component shown in the viewport even when its entity isn't selected. |
| Game View | Draws the shape in game mode inside Lumberyard Editor. Press **Ctrl + G** to enter game mode. |
| **Shape Color** | Picks the color the shape renders in. |
| Radius | The disk's radius.  When the **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |

### Sphere Shape Component Properties

Illustration: See the sphere shape component properties in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)).

Here are the **Sphere Shape** properties.

****

| Name | Description |
| --- | --- |
| Visible | Keeps the component shown in the viewport even when its entity isn't selected. |
| Game View | Draws the shape in game mode inside Lumberyard Editor. Press **Ctrl + G** to enter game mode. |
| **Shape Color** | Picks the color the shape renders in. |
| Radius | The sphere's radius.  When the **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |
