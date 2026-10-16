# Simulating physics behavior with the PhysX system

<a id="source-simulating-physics-behavior-with-the-physx-system"></a> <a id="source-simulating-physics-behavior-with-the-physx-system-1"></a> <a id="source-physx-gems"></a> <a id="source-physx-components"></a> <a id="source-physx-configuration"></a> <a id="source-physx-materials"></a> <a id="source-physx-debugging"></a>

Acting on entities, Lumberyard's PhysX system produces believable physical effects, among them collision detection and rigid body dynamics simulation. Before you can use it, install the [PhysX SDK] through the [Lumberyard Setup Assistant](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-launcher-using.md).

**Note**
Entities using the [Physics (Legacy)](../components/component-reference/ai.md) component, or the legacy [Physics], are not handled by Lumberyard's PhysX system.

**Topics**
+ [PhysX Gems](simulating-physics-behavior-with-the-phys-x-system.md)
+ [PhysX Components](simulating-physics-behavior-with-the-phys-x-system.md)
+ [PhysX Configuration](simulating-physics-behavior-with-the-phys-x-system.md)
+ [PhysX Materials](simulating-physics-behavior-with-the-phys-x-system.md)
+ [PhysX Debugging](simulating-physics-behavior-with-the-phys-x-system.md)
+ [Configuring the PhysX System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration.md)
+ [Physics materials](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-materials.md)
+ [PhysX Scene Queries](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-scene-queries.md)
+ [Dynamic joints with PhysX](dynamic-joints-with-phys-x/phys-x-joint-types.md)
+ [Create global or localized wind forces with PhysX](create-global-or-localized-wind-forces-with-phys-x.md)
+ [Debugging PhysX](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/debugging-physx.md)
+ [PhysX Best Practices](phys-x-best-practices.md)
+ [Simulated destruction with NVIDIA Blast](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/nvidia-blast-intro.md)
+ [Simulate cloth with NVIDIA Cloth](cloth/simulate-cloth-with-nvidia-cloth.md)

### PhysX Gems

These are the gems the PhysX system depends on; you [enable](../rendering/lighting-and-shadows/lighting-arc/ebus-request-bus-interface.md) them through the Project Configurator:
+ **[PhysX](../components/component-reference/ai.md)** – Brings the [NVIDIA PhysX SDK] into Lumberyard. What comes with it: a set of components, editor-driven configuration, Script Canvas hooks, PhysX Visual Debugger support, and a streamlined API abstraction layer for games.

For more information, see [PhysX](../components/component-reference/ai.md).
+ **[PhysX Characters](phys-x-characters.md)** – Adds support for character controllers and ragdolls. The [PhysX](../components/component-reference/ai.md) gem has to be enabled first before you can turn on the PhysX Characters gem.

For more information, see [PhysX Characters](phys-x-characters.md).
+ **[PhysX Debug](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-physx-debug.md)** – Supplies debug visualizations of PhysX scene geometry that console commands and other tools can switch on.

For more information, see [PhysX Debug](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-physx-debug.md).

### PhysX Components

Using the [**Entity Inspector**](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-entity-inspector.md), you can [add](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-working-adding.md) these **PhysX** gem components to entities:
+ **[PhysX Collider](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-collider.md)** – Lets physics objects collide with one another. Without a **PhysX Rigid Body Physics** component an entity is a **static** collider; with one it becomes a **dynamic** collider.
+ **[PhysX Force Region](phys-x-force-region/component-properties.md)** – Lets an entity define a region that pushes physical force onto other entities. On every physics frame, force is applied to whichever entities sit inside the region's bounds.
+ **[PhysX Rigid Body](phys-x-rigid-body/overview.md)** – Lets physics drive an entity's simulation. The rigid body mode is either **kinematic** or **dynamic**. Dynamic rigid bodies react to collisions with other rigid bodies. Kinematic rigid bodies ignore gravity and external forces, taking their motion from scripting instead.
+ **[PhysX Terrain](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/component-physx-terrain.md)** – Adds physical interaction with the terrain. The terrain is exported and saved as an asset that gets loaded at runtime.

These components belong to the **PhysX Characters** gem:
+ **[PhysX Character Controller](phys-x-character-controller/using-the-phys-x-character-controller-component.md)** – Handles a character's basic interactions with the physical world. It can, for instance, govern how slopes and steps are handled, coordinate contact between characters, and stop characters from clipping through walls or terrain.
+ **[PhysX Ragdoll](phys-x-ragdoll.md)** – Drives animation for certain character behaviors. Typically the physical form is a tree of rigid bodies with simple shapes linked together by joints.

### PhysX Configuration

The **PhysX Configuration** window in Lumberyard Editor is where you configure collision layers, collision groups, global settings, and PhysX Visual Debugger settings.

For more information, see [Configuring the PhysX System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration.md).

### PhysX Materials

With PhysX materials, simulation properties can be set per entity. A material shapes how an object behaves on hitting a surface, governing traits such as friction and bounciness. Using the **Asset Editor**, you build a material library, attach the library to a collider, and then pick one material from that library for the collider.

For more information, see [Physics materials](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-materials.md).

### PhysX Debugging

These tools let you confirm how interactions behave inside the simulated world.
+ **PhysX Debug gem** – If you work as a developer or technical artist, the PhysX Debug gem is the recommended choice. It shows the physics world live within Lumberyard Editor's editor mode or game mode. Switching it on happens via console commands or through an immediate-mode GUI (ImGui). In both editor and game modes, PhysX debug lines get drawn.

For more information, see [PhysX Debug](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-gem-physx-debug.md).
+ **PhysX Visual Debugger** – NVIDIA's [PhysX Visual Debugger (PVD)] is a third-party tool handy for in-depth inspection of the PhysX world. Lumberyard can hook its PhysX worlds and scenes up to a live PVD instance. With PVD you can advance through the simulation and study a range of properties closely, at whatever pace suits you.

For information on configuring Lumberyard's connection to PVD, see [Debugger Configuration](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/physx-configuration-debugger.md).

For more information, see [Debugging PhysX](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/debugging-physx.md).
