# Attachment

<a id="source-attachment-behavior-tree-camera-camera-rig-"></a> <a id="source-overview"></a> <a id="source-attachment"></a> <a id="source-attachment-1"></a> <a id="source-attachment-component-properties"></a> <a id="source-ebus-request-bus-interface"></a> <a id="source-ebus-notification-bus-interface"></a>

The **Attachment** component lets one entity bind itself to a bone on another entity's skeleton.

### Attachment Component Properties

The **Attachment** component has the following properties.

****

| Name | Description |
| --- | --- |
| Target entity | Names the character entity you want to attach to. |
| Joint name | Names the joint you want to attach to the entity. |
| Position offset | The x, y, and z local position offset measured from the target bone. |
| Rotation offset | The x, y, and z local rotation offset measured from the target bone. |
| **Scale offset** | The x, y, and z local scale offset measured from the target bone. |
| Attached initially | Whether to bind to the target entity automatically. |
| **Scaling** | How the object's scaling is worked out. You can specify the following values: **Use world scale** scales the attached object in world space; **Use target entity scale** gives it the target entity's scale; **Use target bone scale** gives it the scale of the target entity's joint. |

### EBus Request Bus Interface

Use the following request functions with the event bus (EBus) interface to communicate with other components of your game.

For more information, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Function Name | Description | Parameters | Scriptable |
| --- | --- | --- | --- |
| Attach | Switches an entity's attachment target. The entity breaks away from whatever target it had before. | `targetEntityId` – ID of the entity in which to attach. `targetBoneName` – Name of bone in which to attach the entity. If a bone is not found, then attach to target entity's transform origin. `offsetTransform` – Attachment's offset from target. | Yes |
| Detach | Releases the target from the entity. | None | Yes |
| SetAttachmentOffset | Refreshes the entity's offset from the target. | offsetTransform – Attachment's offset from target. | Yes |

### EBus Notification Bus Interface

Use the following notification functions with the EBus interface to communicate with other components of your game.

For more information, see [Working with the Event Bus (EBus) system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ebus-intro.md).

****

| Function Name | Description | Parameters | Scriptable |
| --- | --- | --- | --- |
| OnAttached | Signals that the entity has bound itself to the target. | targetEntityId – ID of the target in which is being attached. | Yes |
| OnDetached | Signals that the entity is releasing from its target. | `targetEntityId` – ID of the target in which is being detached. | Yes |
