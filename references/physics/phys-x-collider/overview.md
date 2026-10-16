# PhysX Collider: PhysX Collider

<a id="source-physx-collider"></a> <a id="source-physx-collider-1"></a>

Games and real-time applications push physics to resolve within a fraction of a second. To keep that simulation fast, the PhysX Collider component lets you describe collisions between entities using either primitive shapes or PhysX mesh assets. A basic entity like a crate may get by with one PhysX Collider component, whereas heavier objects such as vehicles can call for several.

**Note**
On its own, attaching the PhysX Collider component yields a static (non-moving) entity — think of a wall or a mountain. Making an entity dynamic (moving) additionally calls for a **[PhysX Rigid Body](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-rigid-body-physics.md)** component. That **PhysX Rigid Body Physics** component needs either a primitive collider or a convex mesh collider. Static entities are the only place triangle mesh physics assets function.

Using the PhysX Collider component depends on having the [PhysX](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-physx.md) gem turned on in your project.

Further detail lives in [Simulating physics behavior with the PhysX system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-intro.md).

**Topics**
+ [PhysX Collider properties](properties.md)
+ [Static PhysX entities](static-phys-x-entities.md)
+ [Primitive colliders](static-phys-x-entities.md)
+ [Physics asset colliders](static-phys-x-entities.md)
+ [Collider component mode](collider-component-mode.md)
+ [Colliders as triggers](collider-component-mode.md)
