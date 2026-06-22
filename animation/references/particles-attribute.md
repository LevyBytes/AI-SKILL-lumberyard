# Particles Attribute, Physx Best Practices, Simulating Physics Behavior With The Physx System, Dynamic Joints With Physx

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Particles Attribute; PhysX Best Practices; Simulating physics behavior with the PhysX system; Dynamic joints with PhysX.

## Particles Attribute

### Particles Attribute

The **Particles** attribute is where you set how the particle's basic appearance is controlled.

**Note**
We suggest configuring the **Particles** attribute first, since it holds the **Texture** file that drives most particles.

**Particles Attribute Parameters**

| Name | Description |
| --- | --- |
| Particle Life Time | Sets the lifetime of an individual particle. Once an emitter's lifetime ends, the particles it spawned go on to finish their own lifetime. Valid values: `0+` |
| Remain While Visible | Keeps particles alive until the whole emitter leaves view. This is normally used for emitters that race through space and die, so you avoid particle pooling and other side effects. Default value: false |
| Facing | Sets how the sprite or geometry is oriented in space. You can refine texture orientation further with the rotational parameters below. Default value: **Camera** |
| Blend Type | Applies to 2D particles only and sets how the sprite blends with the background. Default value: **Alpha Based** |
| Material | Opens the **Asset Browser** so you can assign a material for the 2D sprite particles. Different shaders respond uniquely to lighting and environment. Default value: Empty |
| Sorting Method | (GPU only) Turns on intra-GPU emitter sorting. Default value: None |
| Sorting Convergence | (GPU only) Sorts convergence each frame for an odd-to-even merge sort. Default value: `1` |
| Texture | Opens the Asset Browser so you can choose a texture for the 2D sprite particles. Pausing on the input box shows a preview of the texture. Default value: `/Editor/Plugins/ParticleEditorPlugin/defaultparticle.dds` |
| Normal Map | (GPU only) Brings up the **Asset Browser** for picking a normal map for the 2D GPU particles. |
| Glow Map | (GPU only) Brings up the **Asset Browser** for picking a glow map for the 2D GPU particles. The glow map only becomes visible once the **Emissive Lighting** parameter holds a positive value. |
| Texture Tiling | Breaks the texture into tiles for variation and animation. |
| Color | Picks the color and alpha to apply to a particle. |
| Alpha clip | (CPU only) Tailors how the particle **Alpha** value drives opacity or alpha test values. Each parameter holds two values, matching particle **Alpha** = `0` and `1`. They are interpolated per particle by its **Alpha** value and fed into the shader through this equation:  FinalOpacity = saturate( (TextureAlpha - SourceMin) / min(SourceWidth, 1 - SourceMin) ) * Scale |
| Tessellation | Turns on tessellation, drawing more vertices into the sprite. DirectX 11 or higher is required. It helps when Receive Shadows is on, raising shadow resolution; it also helps when Tail Length or Connection are set, smoothing the curves of connected particles. It yields more accurate lighting from point lights. Default value: false |
| Soft Particles | Applies rendering that smooths the intersection of sprites with nearby objects to avoid unnatural seams. Use it sparingly, on particles that need it such as smoke, since it costs slightly more. Use the Softness parameter to set how much of this rendering to apply.Default value: false |
| Motion Blur | (GPU only) Fakes motion blur on GPU particles. Use Blur Strength to set how strong the blur is. |
| Geometry | (CPU only) Launches the Asset Browser window for selecting a 3D object that the particles will use. Default value: empty |
| Geometry in Pieces | (CPU only) Releases the geometry in pieces, each starting at its own location within the asset. This applies only when the Geometry asset holds multiple subobjects. Default value: **Whole**This parameter needs specific names on the nodes in the Maya outliner. Here are examples of acceptable node names:In these examples, the groups and individual nodes carry a `_group` suffix. Because of that, the Maya exporter assumes there is no geometry. A "group has no geometry" error here can be safely ignored. |
| Geometry No Offset | (CPU only) Uses the geometry pivot to center geometry particles. Default value: false |
| Octagonal Shape | (CPU only) Draws sprites as octagons rather than quads, cutting pixel cost. Use it only with textures that fit inside an octagon; otherwise clipping happens. Default value: false |

## PhysX Best Practices

### PhysX Best Practices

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

## Simulating physics behavior with the PhysX system

### Simulating physics behavior with the PhysX system

Acting on entities, Lumberyard's PhysX system produces believable physical effects, among them collision detection and rigid body dynamics simulation. Before you can use it, install the [PhysX SDK] through the [Lumberyard Setup Assistant](lumberyard-launcher-using.md).

**Note**
Entities using the [Physics (Legacy)](component-components.md#component-entity-physics-legacy) component, or the legacy [Physics], are not handled by Lumberyard's PhysX system.

**Topics**
+ [PhysX Gems](#physx-intro-gems)
+ [PhysX Components](#physx-intro-physx-components)
+ [PhysX Configuration](#physx-intro-configuration)
+ [PhysX Materials](#physx-intro-materials)
+ [PhysX Debugging](#physx-intro-debugging)
+ [Configuring the PhysX System](physx-configuration.md)
+ [Physics materials](physx-materials.md)
+ [PhysX Scene Queries](physx-scene-queries.md)
+ [Dynamic joints with PhysX](physx-joint-intro.md)
+ [Create global or localized wind forces with PhysX](wind-provider.md)
+ [Debugging PhysX](debugging-physx.md)
+ [PhysX Best Practices](physx-best-practices.md)
+ [Simulated destruction with NVIDIA Blast](nvidia-blast-intro.md)
+ [Simulate cloth with NVIDIA Cloth](nvidia-cloth-intro.md)

### PhysX Gems

These are the gems the PhysX system depends on; you [enable](gems-system-using-project-configurator.md) them through the Project Configurator:
+ **[PhysX](gems-system-gem-physx.md)** – Brings the [NVIDIA PhysX SDK] into Lumberyard. What comes with it: a set of components, editor-driven configuration, Script Canvas hooks, PhysX Visual Debugger support, and a streamlined API abstraction layer for games.

For more information, see [PhysX](gems-system-gem-physx.md).
+ **[PhysX Characters](gems-system-gem-physx-characters.md)** – Adds support for character controllers and ragdolls. The [PhysX](gems-system-gem-physx.md) gem has to be enabled first before you can turn on the PhysX Characters gem.

For more information, see [PhysX Characters](gems-system-gem-physx-characters.md).
+ **[PhysX Debug](gems-system-gem-physx-debug.md)** – Supplies debug visualizations of PhysX scene geometry that console commands and other tools can switch on.

For more information, see [PhysX Debug](gems-system-gem-physx-debug.md).

### PhysX Components

Using the [**Entity Inspector**](component-entity-inspector.md), you can [add](component-working-adding.md) these **PhysX** gem components to entities:
+ **[PhysX Collider](component-physx-collider.md)** – Lets physics objects collide with one another. Without a **PhysX Rigid Body Physics** component an entity is a **static** collider; with one it becomes a **dynamic** collider.
+ **[PhysX Force Region](component-physx-force-region.md)** – Lets an entity define a region that pushes physical force onto other entities. On every physics frame, force is applied to whichever entities sit inside the region's bounds.
+ **[PhysX Rigid Body](component-physx-rigid-body-physics.md)** – Lets physics drive an entity's simulation. The rigid body mode is either **kinematic** or **dynamic**. Dynamic rigid bodies react to collisions with other rigid bodies. Kinematic rigid bodies ignore gravity and external forces, taking their motion from scripting instead.
+ **[PhysX Terrain](component-physx-terrain.md)** – Adds physical interaction with the terrain. The terrain is exported and saved as an asset that gets loaded at runtime.

These components belong to the **PhysX Characters** gem:
+ **[PhysX Character Controller](component-physx-character-controller.md)** – Handles a character's basic interactions with the physical world. It can, for instance, govern how slopes and steps are handled, coordinate contact between characters, and stop characters from clipping through walls or terrain.
+ **[PhysX Ragdoll](component-physx-ragdoll.md)** – Drives animation for certain character behaviors. Typically the physical form is a tree of rigid bodies with simple shapes linked together by joints.

### PhysX Configuration

The **PhysX Configuration** window in Lumberyard Editor is where you configure collision layers, collision groups, global settings, and PhysX Visual Debugger settings.

For more information, see [Configuring the PhysX System](physx-configuration.md).

### PhysX Materials

With PhysX materials, simulation properties can be set per entity. A material shapes how an object behaves on hitting a surface, governing traits such as friction and bounciness. Using the **Asset Editor**, you build a material library, attach the library to a collider, and then pick one material from that library for the collider.

For more information, see [Physics materials](physx-materials.md).

### PhysX Debugging

These tools let you confirm how interactions behave inside the simulated world.
+ **PhysX Debug gem** – If you work as a developer or technical artist, the PhysX Debug gem is the recommended choice. It shows the physics world live within Lumberyard Editor's editor mode or game mode. Switching it on happens via console commands or through an immediate-mode GUI (ImGui). In both editor and game modes, PhysX debug lines get drawn.

For more information, see [PhysX Debug](gems-system-gem-physx-debug.md).
+ **PhysX Visual Debugger** – NVIDIA's [PhysX Visual Debugger (PVD)] is a third-party tool handy for in-depth inspection of the PhysX world. Lumberyard can hook its PhysX worlds and scenes up to a live PVD instance. With PVD you can advance through the simulation and study a range of properties closely, at whatever pace suits you.

For information on configuring Lumberyard's connection to PVD, see [Debugger Configuration](physx-configuration-debugger.md).

For more information, see [Debugging PhysX](debugging-physx.md).

## Dynamic joints with PhysX

### Dynamic joints with PhysX

PhysX joint components pin the position and orientation of one PhysX rigid body, the *follower*, against a second PhysX rigid body, the *leader*. How many axes the leader rigid body is free to rotate about the joint — zero, one, or two — depends on which PhysX joint type you use.

The picture below offers a quick look at all three joint types. Across the examples, the follower rigid body is the blue sphere, with each joint sitting at the center of its own follower rigid body. The leader rigid body is shown as the red sphere. To keep things readable, the ball-joint and hinge-joint followers are pinned in place, though they could just as well be dynamic rigid bodies like the fixed-joint example. Keep in mind too that the **Local Position** and **Local Rotation** properties of the joint component let you offset a joint away from its follower rigid body.

![[PhysX Joints example]]

**Contents**
+ [PhysX joint types](#physx-joint-types)
+ [PhysX joint setup](#physx-joint-setup)
+ [PhysX Joint configuration](#physx-joint-config)
  + [Position mode](#joint-position)
  + [Rotation mode](#joint-rotation)
  + [Snap position mode](#joint-snap-position)
  + [Snap rotation mode](#joint-snap-rotation)
  + [Maximum Force and Maximum Torque modes](#joint-breakable-properties)
  + [Swing limits mode](#joint-swing-limit)
  + [Twist limits mode](#joint-twist-limit)
  + [Stiffness and Damping modes](#joint-soft-limit-properties)
+ [Notes on stability](#joint-stability)

### PhysX joint types

Details on the three PhysX joint types live in the component references linked here:
+ [ PhysX Ball Joint component reference ](component-physx-ball-joint.md) - With the **PhysX Ball Joint** component, the leader rigid body can rotate freely on two axes.
+ [ PhysX Fixed Joint component reference ](component-physx-fixed-joint.md) - With the **PhysX Fixed Joint** component, the leader rigid body has no rotational freedom on any axis.
+ [ PhysX Hinge Joint component reference ](component-physx-hinge-joint.md) - With the **PhysX Hinge Joint** component, the leader rigid body can rotate freely on a single axis.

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

![[PhysX joint position mode]]

In position mode a translate gizmo appears that you drag to set the joint's **Local Position** against the entity transform.

### Rotation mode

**Applies to:** All Joints

![[PhysX joint rotation mode]]

Rotation mode shows a rotation gizmo you can drag on any axis to set the joint's **Local Rotation** against the entity transform.

### Snap position mode

**Applies to:** Ball Joint and Hinge Joint

![[PhysX joint snap position mode]]

Hovering over an entity in snap position mode draws a highlighted bounding box and target. Clicking that entity snaps the joint's **Local Position** onto the highlighted entity's position. When **Select Lead on Snap** is on in the joint properties, the entity also becomes the joint's **Lead Entity**. You can pick any entity other than the follower entity.

### Snap rotation mode

**Applies to:** Ball Joint

![[PhysX joint snap rotation mode]]

Hovering over an entity in snap rotation mode draws a highlighted bounding box and target. Clicking it snaps the joint's **Local Rotation** onto the highlighted entity's rotation. Any entity except the leader entity may be picked.

### Maximum Force and Maximum Torque modes

**Applies to:** All Joints

![[PhysX joint maximum force and maximum torque modes]]

These modes show a gray box you drag to tune the **Maximum Force** and **Maximum Torque** properties. The maximum force and maximum torque modes and their properties only surface once the joint's **Breakable** property is on.

### Swing limits mode

**Applies to:** Ball Joint

![[PhysX joint swing limits mode]]

Swing limits mode places a ring gizmo at the joint's local root for rotating the swing limits about the joint's x-axis, plus a scale gizmo for scaling those limits — either uniformly or not — on the joint's y- and z-axes. This mode shows up only when the ball joint component's **Limits** property is on.

### Twist limits mode

**Applies to:** Hinge Joint

![[PhysX joint twist limits mode]]

Twist limits mode shows two ring gizmos you drag to tune the **Positive angular limit** and **Negative angular limit** properties. The positive limit is driven by the red ring and the negative limit by the green ring. This mode is available only when the hinge joint component's **Limits** property is on.

### Stiffness and Damping modes

**Applies to:** Ball Joint and Hinge Joint

![[PhysX joint stiffness and damping modes]]

These modes show a gray box you drag to tune the **Stiffness** and **Damping** properties. The stiffness and damping modes and their properties only appear once the joint's **Soft limit** property is on.

### Notes on stability

PhysX joints rely on an iterative solver that, under certain configurations, can fail to hold the constraints — the solver may not converge, for instance. That leads to motion during simulation that is unstable or unexpected. NVIDIA's documentation outlines configurations that help head off these situations. See [Configuring Joints for Best Behavior] in NVIDIA's PhysX Joint documentation.
