# Shapes

<a id="source-request-ebus-interface"></a> <a id="source-shapecomponentrequestsbus"></a> <a id="source-componentrequestsbus"></a> <a id="source-boxshapecomponentrequestsbus"></a> <a id="source-capsuleshapecomponentrequestsbus"></a> <a id="source-compoundshapecomponentrequestsbus"></a> <a id="source-cylindershapecomponentrequestsbus"></a> <a id="source-sphereshapecomponentrequestsbus"></a> <a id="source-shapecomponentnotificationsbus"></a>

Every shape component reaches two distinct request buses. The first, `ShapeComponentRequestsBus`, hands back general details about the shape component. The second, `[`ShapeNameComponentRequestsBus`](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md#component-shape-components-request-bus)`, hands back the property configuration for a given shape.

Through the event bus interface, the request functions below let you communicate with the other components in your game.

For more information, see [Working with the Event Bus (EBus) system](../../ebus/working-with-the-event-bus-ebus-system.md).

### ShapeComponentRequestsBus

The `ShapeComponentRequestsBus` is described in the table below.

****

| Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| DistanceFromPoint | Hands back the smallest distance from a given point to the shape. | `point` – Vector3 point to calculate distance from. | Distance from point to shape. Type: Float | Yes |
| DistanceSquaredFromPoint | Hands back the smallest squared distance from a given point to the shape. | `point` – Vector3 point to calculate square distance from. | Square distance from point to shape. Type: Float | Yes |
| GetEncompassingAabb | Hands back an `AABB` that wraps the whole shape. | None | AZ::Aabb that encompasses the shape. | No |
| GetShapeType | Hands back the component's specified shape type. | None | `AZ::Crc32(shape_name)` For example:  `AZ::Crc32("Box")` | `AZ::Crc32("Sphere")` `AZ::Crc32("Capsule")` `AZ::Crc32("Cylinder")` Yes |
| IsPointInside | Tests whether a given point falls inside or outside a shape. | `point` – Vector3 point to check. | Reports whether the point lies inside or outside the shape. Type: Boolean | Yes |

### ComponentRequestsBus

Each shape component carries its own event bus for reaching that specific shape. These buses share similar functions and differ only by the shape type they request.

#### BoxShapeComponentRequestsBus

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetBoxConfiguration | Hands back the BoxShape's configuration. | None | BoxShapeConfiguration object that contains the configuration for the box shape. | Yes |

#### CapsuleShapeComponentRequestsBus

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetCapsuleConfiguration | Hands back the `CapsuleShape`'s configuration. | None | `CapsuleShapeConfiguration` object that contains the configuration for the capsule shape. | Yes |

#### CompoundShapeComponentRequestsBus

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetCompoundShapeConfiguration | Hands back the `CompoundShape`'s configuration. | None | `CompoundShapeConfiguration` object that contains the configuration for the compound shape. | Yes |

#### CylinderShapeComponentRequestsBus

****

| Request Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetCylinderConfiguration | Hands back the `CylinderShape`'s configuration. | None | CylinderShapeConfiguration object that contains configuration for the cylinder shape. | Yes |

#### SphereShapeComponentRequestsBus

****

| Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| GetSphereConfiguration | Hands back the `SphereShape`'s configuration. | None | `SphereShapeConfiguration` object that contains the configuration for the sphere shape. | Yes |

### ShapeComponentNotificationsBus

A single notification bus, `ShapeComponentNotificationsBus`, is shared by all shapes.

****

| Notification Name | Description | Parameter | Return | Scriptable |
| --- | --- | --- | --- | --- |
| OnShapeChanged | Lets listeners know the shape component has been updated. | `ShapeChangeReasons` – Indicates whether the shape was updated from a transform change or a shape parameter change. | Void | Yes |
