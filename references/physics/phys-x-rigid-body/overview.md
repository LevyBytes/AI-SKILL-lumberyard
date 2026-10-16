# PhysX Rigid Body: PhysX Rigid Body

<a id="source-physx-rigid-body"></a> <a id="source-physx-rigid-body-1"></a>

The **PhysX Rigid Body** component turns the entity into a solid rigid object that can move and collide with other PhysX entities. For instance, drop the **PhysX Rigid Body** component onto an entity to make a projectile.

A **PhysX Rigid Body** component runs in one of two main modes.

**Dynamic**
Lumberyard simulates dynamic rigid bodies in full and has them react to collisions with other rigid bodies. When two dynamic objects collide, Lumberyard applies forces for a believable physics result. Gravity is applied to dynamic-mode rigid bodies as well, though you can switch that off per rigid body on the component. Reach for dynamic rigid bodies on semi-realistic solid objects governed by gravity and other forces.
Dynamic is the default.

**Kinematic**
Kinematic rigid bodies aren't fully simulated. Script moves them, and forces and gravity leave them alone. Movement comes from the `SetKinematicTarget` method you call in script.
Reach for this with objects like moving platforms, doors, or anything that doesn't need full physics simulation.

**Note**
Always put the **PhysX Rigid Body** component at the top of an entity hierarchy. Placing it on a child entity can clash with the entity's world transform and produce undefined behavior.

The **PhysX Rigid Body** components requires the [PhysX](../../components/component-reference/ai.md) gem.

For more information, see [Simulating physics behavior with the PhysX system](../simulating-physics-behavior-with-the-phys-x-system.md).

**Topics**
+ [PhysX Rigid Body component properties](component-properties.md)
+ [Creating a Dynamic PhysX Entity](creating-a-dynamic-phys-x-entity.md)
