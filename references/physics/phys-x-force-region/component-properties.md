# PhysX Force Region: PhysX Force Region, PhysX Force Region Component Properties, Force Types, Linear Damping, Local Space, Point, Simple Drag

<a id="source-physx-force-region"></a> <a id="source-physx-force-region-1"></a> <a id="source-physx-force-region-component-properties"></a> <a id="source-force-types"></a> <a id="source-linear-damping"></a> <a id="source-local-space"></a> <a id="source-point"></a> <a id="source-simple-drag"></a>

The **PhysX Force Region** component lets you mark out a region that pushes physical force onto entities. On every physics simulation frame, it applies force to whatever entities sit within the region's bounds. Use it to fake effects like gravity, slowing things down, or shoving an entity off in a new direction.

Setting up a force region takes the following:
+ Turn on the [PhysX](../../components/component-reference/ai.md) gem for your game project
+ Attach a **[PhysX Collider](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)** component to the same entity
+ On that **PhysX Collider** component, the **Trigger** property must be selected for the force region to work

Whatever shape, size, and orientation you give the **PhysX Collider** component becomes the region that pushes force onto incoming entities.

**Note**
On the **Shape** property, choosing **PhysicsAsset** means you also have to choose a **PxMesh** asset file. A non-convex asset (a triangle mesh, say) won't function as a trigger for collisions.

**Topics**
+ [PhysX Force Region Component Properties](component-properties.md)
+ [Creating a Force Region](spline-follow.md)

### PhysX Force Region Component Properties

Illustration: Force Region component properties. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-force-region.md)).

| Property | Description |
| --- | --- |
| Visible | The component stays visible in the viewport whether or not the entity is selected. |
| Debug Forces | In gameplay mode, a debug arrow is drawn. That arrow shows the net force direction for each entity within the force region. |
| Forces | Lists the force types that operate in the force region. One component can carry several force types. |

### Force Types

A single component can hold several force types. As an entity steps into the force region, it moves by the net of whatever forces you've set.

**Contents**
+ [Linear Damping](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-force-region.md#linear-damping-force)
+ [Local Space](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-force-region.md#local-space-force)
+ [Point](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-force-region.md#point-force)
+ [Simple Drag](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-force-region.md#simple-drag-force)
+ [Spline Follow](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-force-region.md#spline-follow-force)
+ [World Space](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-force-region.md#world-space-force)

#### Linear Damping

Pushes a force counter to an entity's velocity. You might use it, for instance, to mimic a swamp or mud.

| Property | Description |
| --- | --- |
| Damping | How much damping gets applied. Negative values aren't allowed. Higher numbers mean stronger damping. Use `0` for none. |

#### Local Space

Pushes a force in local space, tied to the force region's orientation. You might use it, for instance, to mimic a hair dryer or a vacuum cleaner.

| Property | Description |
| --- | --- |
| Direction | Which way the force points within the force region's local space.   Acceptable input runs from `-1000000` to `1000000`, though Lumberyard Editor normalizes it into the -`1` to `1` range. |
| **Magnitude** | How much force is applied.  A negative value flips the force to the opposite direction. |

#### Point

Pushes a force outward from or inward toward the force region's center. The magnitude decides the direction. You might use it, for instance, to mimic an explosion or a black hole.

| Property | Description |
| --- | --- |
| Magnitude | How much force is applied. A positive value pushes outward; a negative value pulls inward. |

#### Simple Drag

Pushes a force that mimics air resistance. **Simple Drag** always opposes the direction of colliding entities. Bigger and quicker entities feel more drag. Entities get treated as spheres.

| Property | Description |
| --- | --- |
| **Region Density** | The volume's density. Higher numbers raise the drag force.  Only positive values are allowed. |
