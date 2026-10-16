# White Box Collider component: White Box Collider component, White Box Collider properties

<a id="source-white-box-collider-component"></a> <a id="source-white-box-collider-component-1"></a> <a id="source-white-box-collider-properties"></a>

| --- |
| This feature is an [experimental] release and is subject to change.  |

To turn on collision for white box meshes in Lumberyard, add the **White Box Collider** component to an entity that already carries a **White Box** component mesh. The **White Box Collider** component works with collision layers and physics materials. It can be used on static and kinematic white box meshes alike. The component treats the white box mesh itself as the collision surface. In contrast to the **PhysX Collider** component, you don't have to specify a collision shape or supply a PhysX mesh asset.

Above, the animation shows a static **White Box** component carrying the **White Box Collider**. Edits to the **White Box** component can have their collision verified on the spot.

Above, the animation shows a door that was modeled in White Box and driven by a script. Note that editing the **White Box** component makes the **White Box Collider** component register the mesh changes automatically. Those changes are then ready to test immediately.

### White Box Collider properties

****Collision Layer****
The collision layer assigned to this collider. See [Collision Layers](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-collision-layers.md) for more.

****Collides With****
The collision group holding the layers this collider collides against. See [Collision Groups](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-collision-groups.md) for more.

****Physics Material - Library****
Choose the physics material library for this collider.

****Physics Material - Mesh Surfaces****
Pick a material out of the physics material library for this collider. That material applies across the whole white box entity.

****Tag****
Assign a tag to this collider. Tags let you quickly pick out components from script or code.

****Body Type****
Pick **Static** for entities that don't move. Pick **Kinematic** for animated entities.
The White Box collider has to be set to **Static** to interact with the **PhysX Character Controller**.
