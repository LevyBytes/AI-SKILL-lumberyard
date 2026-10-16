# PhysX Ball Joint component: PhysX Ball Joint component, PhysX Ball Joint component properties

<a id="source-physx-ball-joint-component"></a> <a id="source-physx-ball-joint-component-1"></a> <a id="source-physx-ball-joint-component-properties"></a>

The **PhysX Ball Joint** component lets you build a dynamic ball joint that pins an entity to the joint while leaving it free to spin about the joint's y- and z-axes.

### PhysX Ball Joint component properties

Illustration: Properties of the PhysX Ball Joint component ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-ball-joint.md)).

**Local Position**
Set where the joint sits relative to the entity transform.

**Local Rotation**
Set how the joint is rotated relative to the entity transform.

**Lead Entity**
Set the parent entity that drives the joint.

**Breakable**
Once turned on, the joint snaps when enough force hits it. Turning on **Breakable** reveals the **Maximum Force** and **Maximum Torque** properties.
A **PhysX Rigid Body** component with its **Compute Mass** property enabled can end up with very large mass values. When either the entity holding the joint component or the leader entity has **Compute Mass** on, the **Maximum Force** and **Maximum Torque** properties may need quite high values to keep from breaking.

**Maximum Force**
With **Breakable** on, set the greatest force the joint can take before it snaps. Valid values run from **0.01** up to **Infinity**.

**Maximum Torque**
With **Breakable** on, set the greatest torque the joint can take before it snaps. Valid values run from **0.01** up to **Infinity**.

**Display Setup in Viewport**
When on, the viewport draws a cone showing the ball joint's orientation and limits plus a line marking the link between the joint and its leader. The **Y axis angular limit** and the **Z axis angular limit** determine the cone's shape.

**Select Lead on Snap**
When on, snapping the joint onto an entity in component mode designates that entity as the **Lead Entity**. The entity that holds the joint component is left out of this.

**Lead-Follower Collide**
When on, the lead entity and the follower entity (the one carrying the joint component) collide.

**Limit**
When on, angular limits bound the lead entity's motion about the joint axes. Turning on **Limit** reveals the **Soft Limit**, the **Y axis angular limit**, and the **Z axis angular limit** properties.

**Soft Limit**
When on, the lead entity's motion about the joint axes is permitted to go past the set limit. With **Soft Limit** enabled, rotating the lead entity beyond the limit makes its motion act like a spring, slowing and then springing back toward the limit. Turning on **Soft Limit** reveals the **Damping** and **Stiffness** properties.

**Damping**
With **Soft Limit** on, the spring's drive relative to the follower's velocity while it sits outside the rotation limit. Valid values run from **0.001** up to **1000000.0**.

**Stiffness**
With **Soft Limit** on, the spring's drive relative to the follower's position while it sits outside the rotation limit. Valid values run from **0.001** up to **1000000.0**.

**Y axis angular limit**
How far rotation about the joint's y-axis is allowed when **Limit** is on. Valid values run from **0.1** up to **180.0**.

**Z axis angular limit**
How far rotation about the joint's z-axis is allowed when **Limit** is on. Valid values run from **0.1** up to **180.0**.

**Edit**
Clicking this switches on component edit mode. While in component edit mode, every component is locked except the **PhysX Ball Joint** component. You can edit the **PhysX Ball Joint** component's properties in **Perspective**. Hit **Tab** to step through the component edit modes. Click **Done** to leave component mode.
