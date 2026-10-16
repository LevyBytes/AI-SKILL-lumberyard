# Dynamic joints with PhysX

<a id="source-rotation-mode"></a> <a id="source-snap-position-mode"></a> <a id="source-snap-rotation-mode"></a> <a id="source-maximum-force-and-maximum-torque-modes"></a> <a id="source-swing-limits-mode"></a> <a id="source-twist-limits-mode"></a> <a id="source-stiffness-and-damping-modes"></a> <a id="source-notes-on-stability"></a>

**Applies to:** All Joints

Illustration: PhysX joint rotation mode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-joint-intro.md)).

Rotation mode shows a rotation gizmo you can drag on any axis to set the joint's **Local Rotation** against the entity transform.

### Snap position mode

**Applies to:** Ball Joint and Hinge Joint

Illustration: PhysX joint snap position mode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-joint-intro.md)).

Hovering over an entity in snap position mode draws a highlighted bounding box and target. Clicking that entity snaps the joint's **Local Position** onto the highlighted entity's position. When **Select Lead on Snap** is on in the joint properties, the entity also becomes the joint's **Lead Entity**. You can pick any entity other than the follower entity.

### Snap rotation mode

**Applies to:** Ball Joint

Illustration: PhysX joint snap rotation mode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-joint-intro.md)).

Hovering over an entity in snap rotation mode draws a highlighted bounding box and target. Clicking it snaps the joint's **Local Rotation** onto the highlighted entity's rotation. Any entity except the leader entity may be picked.

### Maximum Force and Maximum Torque modes

**Applies to:** All Joints

Illustration: PhysX joint maximum force and maximum torque modes ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-joint-intro.md)).

These modes show a gray box you drag to tune the **Maximum Force** and **Maximum Torque** properties. The maximum force and maximum torque modes and their properties only surface once the joint's **Breakable** property is on.

### Swing limits mode

**Applies to:** Ball Joint

Illustration: PhysX joint swing limits mode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-joint-intro.md)).

Swing limits mode places a ring gizmo at the joint's local root for rotating the swing limits about the joint's x-axis, plus a scale gizmo for scaling those limits — either uniformly or not — on the joint's y- and z-axes. This mode shows up only when the ball joint component's **Limits** property is on.

### Twist limits mode

**Applies to:** Hinge Joint

Illustration: PhysX joint twist limits mode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-joint-intro.md)).

Twist limits mode shows two ring gizmos you drag to tune the **Positive angular limit** and **Negative angular limit** properties. The positive limit is driven by the red ring and the negative limit by the green ring. This mode is available only when the hinge joint component's **Limits** property is on.

### Stiffness and Damping modes

**Applies to:** Ball Joint and Hinge Joint

Illustration: PhysX joint stiffness and damping modes ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-joint-intro.md)).

These modes show a gray box you drag to tune the **Stiffness** and **Damping** properties. The stiffness and damping modes and their properties only appear once the joint's **Soft limit** property is on.

### Notes on stability

PhysX joints rely on an iterative solver that, under certain configurations, can fail to hold the constraints — the solver may not converge, for instance. That leads to motion during simulation that is unstable or unexpected. NVIDIA's documentation outlines configurations that help head off these situations. See [Configuring Joints for Best Behavior] in NVIDIA's PhysX Joint documentation.

Prerequisites: [owning Dynamic joints with PhysX context](phys-x-joint-types.md).
