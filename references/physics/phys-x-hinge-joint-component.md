# PhysX Hinge Joint component

<a id="source-physx-hinge-joint-component-physx-terrain-random-timed-spawner-river-request-bus-interface-"></a> <a id="source-overview"></a> <a id="source-physx-hinge-joint-component"></a> <a id="source-physx-hinge-joint-component-1"></a> <a id="source-physx-hinge-joint-component-properties"></a>

The **PhysX Hinge Joint** component lets you build a dynamic hinge joint that pins an entity to the joint while letting it rotate about the joint's x-axis.

### PhysX Hinge Joint component properties

Illustration: Properties of the PhysX Hinge Joint component ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-hinge-joint.md)).

**Local Position**
Sets where the joint sits relative to the entity transform.

**Local Rotation**
Sets the joint's rotation relative to the entity transform.

**Lead Entity**
Names the parent entity that will drive the joint.

**Breakable**
With this on, enough force will break the joint. Turning **Breakable** on reveals the **Maximum Force** and **Maximum Torque** properties.
A **PhysX Rigid Body** component with **Compute Mass** turned on can end up with a very large mass. When either the entity holding the joint component or the leader entity has **Compute Mass** on, you may need very high **Maximum Force** and **Maximum Torque** values to keep the joint from breaking.

**Maximum Force**
With **Breakable** on, sets how much force the joint withstands before it breaks. Valid values range from **0.01** to **Infinity**.

**Maximum Torque**
With **Breakable** on, sets how much torque the joint withstands before it breaks. Valid values range from **0.01** to **Infinity**.

**Display Setup in Viewport**
With this on, three planes appear marking the joint's orientation and limits. The red and green planes mark the **Positive angular limit** and **Negative angular limit**, while the white plane marks the joint's 0 degree rotation. Where the three planes meet is the hinge joint's x-axis. A line shows how the joint connects to the **Lead Entity**.

**Select Lead on Snap**
With this on, snapping the joint onto an entity in component mode makes that entity the **Lead Entity**. The operation skips the entity that holds the joint component.

**Lead-Follower Collide**
With this on, the lead entity and the follower entity (the one carrying the joint component) will collide.

**Limit**
With this on, angular limits constrain how far the lead entity moves around the joint axis. Turning **Limit** on reveals the **Soft Limit**, **Positive angular limit**, and **Negative angular limit** properties.

**Soft Limit**
With this on, the lead entity's movement around the joint axis can push past the set limit. When **Soft Limit** is on and the lead entity rotates beyond the limit, its motion behaves like a spring, slowing and then springing back toward the limit area. Turning **Soft Limit** on reveals the **Damping** and **Stiffness** properties.

**Damping**
With **Soft Limit** on, this is the spring's drive relative to the follower's velocity once it passes the rotation limit. Valid values range from **0.001** to **1000000.0**.

**Stiffness**
With **Soft Limit** on, this is the spring's drive relative to the follower's position once it passes the rotation limit. Valid values range from **0.001** to **1000000.0**.

**Positive angular limit**
With **Limit** on, the positive rotation cap around the joint's axis. Valid values range from **0.1** to **360.0**.

**Negative angular limit**
With **Limit** on, the negative rotation cap around the joint's axis. Valid values range from **0.1** to **360.0**.

**Edit**
Clicking this turns on component edit mode. While in it, every component is locked apart from the **PhysX Ball Joint** component, whose properties you can edit in **Perspective**. Cycle through the component edit modes with **Tab**. Exit component mode by clicking **Done**.
