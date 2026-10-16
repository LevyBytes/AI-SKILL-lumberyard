# PhysX Rigid Body: PhysX Rigid Body component properties

<a id="source-physx-rigid-body-component-properties"></a>

Illustration: PhysX Rigid Body component properties. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-rigid-body-physics.md)).

These are the properties on the **PhysX Rigid Body** component.

**Initial linear velocity**
Sets the rigid body's starting linear velocity at spawn, producing motion along that velocity's direction.

**Initial angular velocity**
Sets the rigid body's starting angular velocity at spawn, producing rotation along that velocity's direction.

**Linear damping**
Sets how fast linear velocity decays over time even with no forces on the rigid body. A non-zero value will eventually halt the rigid body when no linear force is applied.
The value has to be non-negative, between **0** and **infinity**.

**Angular damping**
Sets how fast angular velocity decays over time even with no forces on the rigid body. A non-zero value will eventually halt the rigid body when no torque force is applied.
The value has to be non-negative, between **0** and **infinity**.

**Sleep threshold**
Sets the kinetic energy per unit mass under which the rigid body may go to sleep.
The value has to be non-negative, between **0** and **infinity**.

**Start asleep**
With this on, the rigid body component spawns asleep and wakes once a strong enough force is applied.

**Interpolate motion**
With this on, the motion produced by the simulation is smoothed.
Turn it on for objects needing smooth motion, like vehicles.

**Gravity enabled**
With this on, gravity acts on the rigid body. This only matters for dynamic rigid bodies.

**Kinematic**
With this on, the rigid body is kinematic. Gravity and other forces leave it alone, and script moves it instead.
With this off, the rigid body is dynamic. It reacts to gravity and other forces, and PhysX simulates its motion.

**CCD enabled**
With this on, the rigid body uses continuous collision detection (CCD). It helps fast-moving objects keep collision detection accurate. Turning continuous collision detection on exposes two more properties, **Min advance coefficient** and **CCD Friction**.
To use this property, you also have to set **Continuous Collision Detection** in the **PhysX Configuration** window. See [World Configuration](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-global.md#physx-configuration-global-world).

**Min advance coefficient**
Smaller values curb clipping but can hurt motion smoothness.
The value has to be a decimal between **0.01** and **0.99**.

**CCD friction**
With this on, friction kicks in while CCD collisions are resolved.

**Compute mass**
With this on, the rigid body's mass is computed.

**Mass**
With **Compute Mass** off, you can set a **Mass** value for the PhysX rigid body. Valid **Mass** values range for **0** to **Infinity**.

**Compute COM**
With this on, the rigid body's center of mass is computed.

**COM offset**
With **Compute COM** off, you can give the center of mass as an offset.

**Compute inertia**
With this on, inertia is computed from the rigid body's mass and shape.

**Inertia diagonal**
With **Compute inertia** off, the **Inertia diagonal** you supply becomes the inertia tensor's diagonal entries.

**Maximum angular velocity**
Angular velocity gets clamped to the value you set. Valid values range from **0** to **infinity**.

**Include non-simulated shapes in Mass**
With this on, non-simulated shapes count toward the mass, center of mass, and inertia calculations.

**Debug draw COM**
With this on, the center of mass is shown for this PhysX rigid body.


Prerequisites: [owning PhysX Rigid Body context](overview.md).
