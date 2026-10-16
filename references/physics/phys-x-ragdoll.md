# PhysX Ragdoll

<a id="source-physx-ragdoll-physx-rigid-body-point-light-projector-light-"></a> <a id="source-overview"></a> <a id="source-physx-ragdoll"></a> <a id="source-physx-ragdoll-1"></a> <a id="source-using-the-physx-ragdoll-component"></a> <a id="source-physx-ragdoll-component-properties"></a>

The **PhysX Ragdoll** component lets you give a character in the animation system a physical body and drive behaviors such as hit reactions and death. That body is a tree of rigid bodies with simple shapes joined together. Tune the ragdoll's settings however you need for believable physics and good performance.

The **PhysX Ragdoll** component depends on the [PhysX Characters](phys-x-characters.md) gem.

For more on the PhysX system, see [Simulating physics behavior with the PhysX system](simulating-physics-behavior-with-the-phys-x-system.md).

### Using the PhysX Ragdoll Component

Building a ragdoll relies on the PhysX system together with the **Animation Editor**.

**To use the PhysX Ragdoll component**

1. From Lumberyard Editor, attach the **PhysX Ragdoll** component to an entity that stands in for a character. See [Adding Components to an Entity](../components/adding-components-to-an-entity.md) for details.

1. Choose **Tools**, **Animation Editor**.

1. With the **Animation Editor**, build and steer the ragdoll's physical body. See [Creating and Simulating a PhysX Ragdoll](creating-and-simulating-a-phys-x-ragdoll/setting-up-a-ragdoll.md) for details.

### PhysX Ragdoll Component Properties

Illustration: PhysX Ragdoll component properties. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-ragdoll.md)).

| Property | Description |
| --- | --- |
| Position Iteration Count | How many iterations go toward joint stability and accuracy.  A higher count looks more realistic but costs performance.  A lower count can misbehave, with joints coming apart and ragdoll pieces sinking into the terrain. Default: `16` Valid values: `1` to `255` |
| Velocity Iteration Count | How many iterations go toward sorting out collisions — things like rigid body intersection and restitution (bounciness).  A higher count resolves collisions per the material settings but costs performance.  Lower the count to cut your ragdoll's restitution. Default: `8` Valid values: `1` to `255` |
| Enable Joint Projection | When set, joint projection holds joint constraints together under stress, like ragdoll pieces flailing around. It can make things look more plausible. On by default. |
| Joint Projection Linear Tolerance | The largest linear deviation PhysX permits per joint. Going below `0.001` meters tends to cause jitter, so it's discouraged.  Editing this requires the **Enable Joint Projection** property to be set. Default: `0.001` |
| Joint Projection Angular Tolerance | The largest angular deviation PhysX permits per joint. Going below `1` degree tends to cause jitter, so it's discouraged.  Editing this requires the **Enable Joint Projection** property to be set. Default: `1` |
