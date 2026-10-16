# PhysX Best Practices: PhysX Best Practices

<a id="source-physx-best-practices"></a> <a id="source-physx-best-practices-1"></a>

Keep the following best practices in mind as you work with PhysX.
+ When a collider pushes into terrain, odd things can happen — the object may launch skyward, judder, or sap performance. Keep colliders from overlapping terrain. Where overlap is unavoidable, use a small collider size. To soften these situations, clear the **Persistent Contact Manifold** check box, found on the **Global Configuration** tab within the **PhysX Configuration** tool.
+ For the **Animation Editor** to recognize it, the **PhysX Character Controller component** must live on the very same entity that carries the **Actor** component.
+ If you check the **Static** box on the **Transform** component of an entity that also holds a **PhysX Rigid Body** component, the rigid body acts statically and a warning shows up flagging the clash between the **PhysX Rigid Body** component and the **Static** transform option.
+ When you add the **PhysX Collider** component to entities, favor a primitive shape (box, capsule, or sphere) for the collider. Those shape colliders run faster and should be your first choice whenever you can use them.
**Warning**
Steer clear of non-uniform scaling on entities that carry PhysX components.
If a non-uniform scale really must go on an entity with PhysX components, do the following:
Add a child entity beneath the entity that holds the PhysX components.
On that child entity, add a **Mesh** component.
Make sure the **Transform** component carries the non-uniform scaling.
Adjust the **PhysX Collider** dimensions as needed.
Move the center of mass so it sits at the center of the object.
