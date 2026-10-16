# PhysX Collider: Static PhysX entities, Primitive colliders, Physics asset colliders

<a id="source-static-physx-entities"></a> <a id="source-primitive-colliders"></a> <a id="source-physics-asset-colliders"></a>

A static PhysX entity stays put while still interacting with other entities.

**To create a static PhysX entity**

1. Create an entity. See [Creating an Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) for details.

1. From the **Entity Inspector**, choose **Add Component** and pick the **[Mesh](../../rendering/mesh.md)** component.

1. On the **Mesh** component, set a mesh asset in the **Mesh asset** property.

1. Back in the **Entity Inspector**, choose **Add Component** and pick the **PhysX Collider** component.

1. On the **PhysX Collider** component, set **Shape** to **Box** and adjust the **Dimensions** property until the box wraps the mesh asset.

1. Hit **Control+G** to switch into play mode. Lacking a **PhysX Rigid Body** component, your entity stays static and won't move.
Illustration: PhysX Collider component example entity that is static. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).
**Tip**
Turn on the **Static** property of the **[Transform](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-transform.md)** component. Doing so unlocks optimizations meant for static entities.

### Primitive colliders

Adding the **PhysX Collider** component to an entity lets you choose from these basic collider shapes.
+ **Sphere**
+ **Box**
+ **Capsule**

No underlying mesh backs these primitive shapes. Since dimensions rather than a mesh define them, they run fast and are worth using whenever you can.

### Physics asset colliders

Physics asset colliders come either from meshes authored in a modeling application or from convex meshes the FBX exporter generates automatically. Their added complexity over plain shapes makes them less efficient. Save physics asset colliders for situations needing collision detection that hugs the visible mesh's intricate form more closely. See [FBX Settings PhysX export](../../assets/fbx/fbx-settings-phys-x-export.md) to generate PhysX collider mesh assets for your project.

**Note**
To set up a mesh collider with varying properties:
Build the mesh collider in a third-party content creation tool, then run it through the FBX exporter to bring it into your project. A mesh collider made this way only attaches to static entities.
Otherwise, hang several **PhysX Collider** components on the entity and give each its own PhysX collider shape and properties.

**To create a mesh collider**

1. Create an entity. See [Creating an Entity](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/creating-entity.md) for details.

1. From the **Entity Inspector**, choose **Add Component** and pick **[Mesh](../../rendering/mesh.md)**.

1. On the **Mesh** component, set a mesh asset in the **Mesh asset** property.

1. Back in the **Entity Inspector**, choose **Add Component** and pick **PhysX Collider**.
**Note**
When the asset you assigned to the **Mesh** component already holds a PhysX collider mesh asset, the **PhysX Collider** sets its **Shape** to **Physics Asset** and its **PhysX Mesh** to that collider mesh automatically. When more than one PhysX collider mesh asset is present, whichever one is found first goes into the **PhysX Mesh** property.

1. In the **PhysX Collider** properties, confirm that **Shape** is set to **Physics Asset**.

1. For **PhysX Mesh**, confirm the PhysX collider mesh asset you want is selected. To swap the mesh asset, click the **...** button beside **PhysX Mesh**.
Illustration: PhysX Collider component properties for asset and PhysX collision mesh. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).
**Note**
See [FBX Settings PhysX export](../../assets/fbx/fbx-settings-phys-x-export.md) to generate PhysX collider mesh assets for your project.
**Example**

Rather than a primitive shape, this entity carries a PhysX collider mesh asset on its **PhysX Collider** component.
Illustration: PhysX Collider component with a custom PhysX collider mesh asset to create a custom collider shape. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)).

**Note**
To turn an entity dynamic, open the **Entity Inspector**, choose **Add Component**, and pick the **PhysX Rigid Body Physics** component.
Dynamic colliders accept only primitive shapes and convex meshes. Assign a triangle mesh and the collider stops working. With dynamic objects, remember to turn off the **Static** property on your entity's **Transform** component.


Prerequisites: [owning PhysX Collider context](overview.md).
