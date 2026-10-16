# Shapes

<a id="source-shapes-cylinder-capsule-disk-box-sphere-compound"></a> <a id="source-shapes-cylinder-capsule-disk-box-sphere-compound-1"></a> <a id="source-scaling-shapes"></a> <a id="source-box-shape-component-properties"></a>

Attach shape components to entities whose other components depend on shapes.

For instance, add shape components to your entities so they can define volumes for the cases below:
+ Build a trigger volume with the**[Trigger Area](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-triggerarea.md)** component. Any entity that enters the volume sets off an action.
+ Build a collision volume with the **[PhysX Collider](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)** component. Entities striking the collision volume react to the hit, for example by slowing or bouncing back.
+ Set up reverb or echo with the **[Audio Environment](../../../audio/audio-environment.md)** component.
+ Mark out an audio area with the **[Audio Trigger](../../../audio/audio-trigger/properties.md)** component so a particular sound plays in that part of the level.

**Note**
Only a single shape component can go on one entity. When an entity needs more than one shape, give it child entities.

A generic `ShapeService` ships with every shape component and exposes the behavior shared by all shapes. Each shape additionally offers a more specific service, for example `BoxShapeService` or `SphereShapeService`.

These are the shapes and properties that the **Shape** component covers:

**Topics**
+ [Scaling Shapes](scaling-shapes.md)
+ [Box Shape Component Properties](scaling-shapes.md)
+ [Capsule Shape Component Properties](capsule-shape-component-properties.md)
+ [Compound Shape Component Properties](capsule-shape-component-properties.md)
+ [Cylinder Shape Component Properties](capsule-shape-component-properties.md)
+ [Disk Shape Component Properties](capsule-shape-component-properties.md)
+ [Sphere Shape Component Properties](capsule-shape-component-properties.md)
+ [Request EBus Interface](request-ebus-interface.md)

### Scaling Shapes

The recommended way to scale a shape is to edit the shape component's own properties, for instance **Dimensions**, **Height**, and **Radius**.

Illustration: Scale a Box Shape by adjusting its Dimensions values. Scale a Cylinder Shape by adjusting its Height and Radius values. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)).

**Tip**
Edit the shape component's properties rather than the [Scale tool](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-editor-toolbars.md#lumberyard-editor-toolbars-editmode), which instead alters the entity's **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component.

**Example**
The examples below show the different kinds of scaling:

1. With nonuniform scaling, editing an entity's transform scale gives **X**, **Y**, and **Z** different values.

1. With uniform scaling, **X**, **Y**, and **Z** all share one value.

1. With uniform normalized scaling, every scale value equals `1`.

Illustration: Nonuniform scaling (1), where X, Y, and Z have different values. Uniform scaling (2), where X, Y, and Z values are the same (in this case, 4). Uniform normalized scaling (3), where X, Y, and Z values are all 1. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)).
When an entity has been scaled nonuniformly, rendering and intersection tests fall back on the largest element of the scale vector. That can function, but the recommended approach is a uniform and ideally normalized (`1`, `1`, `1`) transform scale, like the third example.

### Box Shape Component Properties

Illustration: The box shape component properties in Lumberyard Editor. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)).

These are the properties on the **Box Shape** component.

****

| Name | Description |
| --- | --- |
| Visible | Keeps the component shown in the viewport even when its entity isn't selected. |
| Game View | Draws the box shape in game mode inside Lumberyard Editor. Press **Ctrl+G** to enter game mode. |
| **Shape Color** | Picks the color the shape renders in. |
| Dimensions | The shape's size along all three axes in local space.  When the **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component adds a scale, these dimensions get multiplied by that same value. |
| **Edit** | Choosing Edit locks the component for editing. For more information, see [Editing Components in the Viewport](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/edit-mode-for-components.md). |

The **Box Shape** component also brings its own Component Mode, with one linear manipulator per axis.

Illustration: Box Shape component in the viewport. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-shapes.md)).
