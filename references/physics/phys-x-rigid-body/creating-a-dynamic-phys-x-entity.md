# PhysX Rigid Body: Creating a Dynamic PhysX Entity

<a id="source-creating-a-dynamic-physx-entity"></a>

When a PhysX entity is dynamic, it's free to move around and bump into other entities.

**To create a dynamic PhysX entity**

1. Create an entity. See [Creating an Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) for details.

1. From the **Entity Inspector**, choose **Add Component** and pick a **[Mesh](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-static-mesh.md)** component.

1. For **Mesh asset**, choose the mesh asset that makes your entity visible, such as a `box.cgf`.

1. Attach the **PhysX Collider** component to the entity.

1. Attach the **PhysX Rigid Body** component to the entity.

1. Build a second entity to serve as your PhysX terrain. See the **[PhysX Terrain](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-terrain.md)** component for details.

1. Press **Ctrl+G** to enter gameplay mode.
**Example**

This entity carries a **PhysX Collider** component and a **PhysX Rigid Body** component. Being dynamic, the object drops and then strikes the **PhysX Terrain** component.
Illustration: Animated example of a dynamic entity falling to the terrain and bouncing around. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-rigid-body-physics.md)).
**Note**
On the **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component, clear the **Static** property. That keeps the mesh moving along with the physics simulation.


Prerequisites: [owning PhysX Rigid Body context](overview.md).
