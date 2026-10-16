# Dynamic joints with PhysX: Dynamic joints with PhysX, PhysX joint types, PhysX joint setup, PhysX Joint configuration, Position mode

<a id="source-dynamic-joints-with-physx"></a> <a id="source-dynamic-joints-with-physx-1"></a> <a id="source-physx-joint-types"></a> <a id="source-physx-joint-setup"></a> <a id="source-physx-joint-configuration"></a> <a id="source-position-mode"></a>

PhysX joint components pin the position and orientation of one PhysX rigid body, the *follower*, against a second PhysX rigid body, the *leader*. How many axes the leader rigid body is free to rotate about the joint — zero, one, or two — depends on which PhysX joint type you use.

The picture below offers a quick look at all three joint types. Across the examples, the follower rigid body is the blue sphere, with each joint sitting at the center of its own follower rigid body. The leader rigid body is shown as the red sphere. To keep things readable, the ball-joint and hinge-joint followers are pinned in place, though they could just as well be dynamic rigid bodies like the fixed-joint example. Keep in mind too that the **Local Position** and **Local Rotation** properties of the joint component let you offset a joint away from its follower rigid body.

Illustration: PhysX Joints example ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-joint-intro.md)).

**Contents**
+ [PhysX joint types](phys-x-joint-types.md)
+ [PhysX joint setup](phys-x-joint-types.md)
+ [PhysX Joint configuration](phys-x-joint-types.md)
  + [Position mode](phys-x-joint-types.md)
  + [Rotation mode](rotation-mode.md)
  + [Snap position mode](rotation-mode.md)
  + [Snap rotation mode](rotation-mode.md)
  + [Maximum Force and Maximum Torque modes](rotation-mode.md)
  + [Swing limits mode](rotation-mode.md)
  + [Twist limits mode](rotation-mode.md)
  + [Stiffness and Damping modes](rotation-mode.md)
+ [Notes on stability](rotation-mode.md)

### PhysX joint types

Details on the three PhysX joint types live in the component references linked here:
+ [ PhysX Ball Joint component reference ](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-ball-joint.md) - With the **PhysX Ball Joint** component, the leader rigid body can rotate freely on two axes.
+ [ PhysX Fixed Joint component reference ](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-fixed-joint.md) - With the **PhysX Fixed Joint** component, the leader rigid body has no rotational freedom on any axis.
+ [ PhysX Hinge Joint component reference ](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-hinge-joint.md) - With the **PhysX Hinge Joint** component, the leader rigid body can rotate freely on a single axis.

### PhysX joint setup

Every joint type is set up in the same way.

**To set up a PhysX joint**

1. Make an entity to hold both the joint and the follower rigid body.

1. Add a fresh entity. Right-click within **Perspective** and pick **Create enity** from the context menu.

1. Attach a **PhysX Rigid Body** component to that entity.

1. Attach a **PhysX Collider** component to the entity as well. Angle limits depend on it being present. Joints will still function without a PhysX Collider component, but the angle limits might go unenforced. The same holds when trigger colliders are in use.

1.  Attach one of these PhysX joint components:
      + **PhysX Ball Joint**
      + **PhysX Fixed Joint**
      + **PhysX Hinge Joint**

1. A joint's position and orientation are stated as an offset relative to the follower. Tune that placement through the **Local Position** and **Local Rotation** fields on the PhysX joint component.

1. Make another entity for the leader rigid body.

1. Add a fresh entity.

1. Attach a **PhysX Rigid Body** component to the entity.

1. Attach a **PhysX Collider** component to the entity.

1. Point the joint's **Lead Entity** property at the leader entity.

1. Within the Joint component, hit the **Target** button beside the **Lead Entity** property to begin selecting an entity.

1. Back in **Perspective**, click the leader entity to choose it and bind it to the **Lead Entity** property.

### PhysX Joint configuration

Each joint component carries an **Edit** button that turns on component edit mode. While in that mode, the joint's properties can be edited directly in **Perspective**. Component edit mode offers a handful of edit contexts; press **Tab** to step through them. Whichever context is active shows at the foot of the **Perspective** pane.

### Position mode

**Applies to:** All Joints

Illustration: PhysX joint position mode ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-joint-intro.md)).

In position mode a translate gizmo appears that you drag to set the joint's **Local Position** against the entity transform.
