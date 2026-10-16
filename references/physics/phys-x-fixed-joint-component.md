# PhysX Fixed Joint component: PhysX Fixed Joint component, PhysX Fixed Joint component properties

<a id="source-physx-fixed-joint-component"></a> <a id="source-physx-fixed-joint-component-1"></a> <a id="source-physx-fixed-joint-component-properties"></a>

The **PhysX Fixed Joint** component lets you build a dynamic fixed joint that pins an entity to the joint with zero degrees of freedom on any axis.

### PhysX Fixed Joint component properties

Illustration: Properties of the PhysX Fixed Joint component ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-fixed-joint.md)).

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
With this on, a line is drawn to show how the joint connects to its leader.

**Select Lead on Snap**
With this on, snapping the joint onto an entity in component mode makes that entity the **Lead Entity**. The operation skips the entity that holds the joint component.

**Lead-Follower Collide**
With this on, the lead entity and the follower entity (the one carrying the joint component) will collide.

**Edit**
Clicking this turns on component edit mode. While in it, every component is locked apart from the **PhysX Ball Joint** component, whose properties you can edit in **Perspective**. Cycle through the component edit modes with **Tab**. Exit component mode by clicking **Done**.
