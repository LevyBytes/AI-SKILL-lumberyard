# Simulate Cloth With Nvidia Cloth, Cloth For Mesh Components, Advanced Particle Techniques, Particle Debugging With Console Variables ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Simulate cloth with NVIDIA Cloth; Cloth for Mesh components; Advanced Particle Techniques; Particle Debugging with Console Variables; Beam Emitter \(CPU\).

## Simulate cloth with NVIDIA Cloth

### Simulate cloth with NVIDIA Cloth

This feature is in preview release and is subject to change.

Using **NVIDIA Cloth** in Amazon Lumberyard, you can build believable cloth simulations for entities that hold **Actor** or **Mesh** components. The **NVIDIA Cloth** gem hands you a component that simulates cloth on any mesh once a **Cloth** modifier has been applied to it in **FBX Settings**.

Working with **NVIDIA Cloth** requires that you enable the [NVIDIA Cloth gem](nvidia-cloth.md).

### NVIDIA Cloth features

+ Apply cloth data to meshes imported from `.fbx` files.
+ Add cloth simulation to entities containing **Mesh** and **Actor** components.
+ Cloth mesh simplification and static triangle removal allow you to use complex cloth meshes and yield faster cloth simulation.
+ Define **Inverse mass**, **Motion constraints**, and **Backstop** per cloth particle with vertex color streams you create.
+ Blend between cloth simulation and actor keyframe animation with motion constraints.
+ Add cloth colliders to actors with **Animation Editor**.
+ Add local wind forces to your cloth simulations or use force regions to simulate wind.
+ Simulate cloth in parallel across available CPU cores, or simulate cloth on a discrete GPU that supports NVIDIA CUDA (Windows 10 only).
+ **NVIDIA Cloth** gem's public API allows other systems and gems to access cloth simulation functionality.
+ Debug cloth simulations and constraints with real-time cloth debug visualizations.

### Using NVIDIA Cloth

[Cloth component](component-cloth.md) - Cloth component reference.

[Cloth for Mesh components](nvidia-cloth-meshes.md) - Create cloth for entities containing **Mesh** components.

[Cloth for Actor components](nvidia-cloth-actors.md) - Create cloth for entities containing **Actor** components.

[Per vertex properties for cloth](nvidia-cloth-vertex-data.md) - Use per vertex properties to define the **Inverse mass**, **Motion constraints**, and **Backstop** to create higher quality and more predictable cloth simulations.

[Cloth simulation constraints](nvidia-cloth-constraints.md) - An overview of how **Motion constraints** and **Backstop** work to improve the results of cloth simulations.

[Cloth visual debugger](nvidia-cloth-debugging.md) - Enable the visual debugger for cloth simulations.

[GPU cloth simulation with NVIDIA CUDA](nvidia-cloth-gpu.md) - Install NVIDIA CUDA to enable GPU acceleration for NVIDIA Cloth.

### NVIDIA Cloth references

[NVIDIA Cloth documentation] at the NVIDIA GAMEWORKS developer portal.

## Cloth for Mesh components

### Cloth for Mesh components

This feature is in preview release and is subject to change.

**Cloth** depends on the **NVIDIA Cloth** gem being enabled. For more information, see the [NVIDIA Cloth gem](nvidia-cloth.md) documentation.

Cloth assets for **Mesh**-component entities can be authored in whatever content creation tool you prefer and brought into Lumberyard through an `.fbx` file. Such a mesh asset is expected to include:
+ A cloth mesh that Lumberyard will simulate and render.
  + Per-vertex mass and constraint data can be painted onto the cloth using your content tool's vertex color feature. For more information see [Per vertex properties for cloth](nvidia-cloth-vertex-data.md).
+ **Optional** - Any other static mesh. For instance, if a flag is simulated as cloth, you might add a separate mesh for its pole.

**Note**
Sample **Mesh** component cloth assets ship inside the **NVIDIA Cloth** gem directory, at `/dev/Gems/NvCloth/Assets/Objects/cloth/Environment/`.

For imformation on exporting mesh assets, see [FBX Settings mesh export](fbx-mesh-export.md)

### Add Cloth to Mesh components

You make cloth by attaching a **Cloth** component to an entity that already carries a **Mesh** component, then tuning that **Cloth** component's properties.

1. Within Lumberyard Editor, drop a new entity into the level.

1. Attach a **Mesh** component to the entity and point it at the mesh asset and material.

1. Attach a **Cloth** component to the entity.

1. Configure the cloth data on the mesh asset.

1. Use the button next to the **Mesh node** property to bring up the **FBX Settings** window.
![[Amazon Lumberyard cloth component mesh node select.]]

1. In the **FBX Settings** window, go to the **Meshes** tab and pick **Add Modifier**, **Cloth**.

1. Within the **Cloth** modifier area:

1. Pick the cloth mesh from the drop-down list.

1. Where it applies, pick the vertex color stream and channel holding the **Inverse Masses** data. Absent that data, every vertex falls back to an inverse mass of 1.0.

1. Where it applies, pick the vertex color stream and channel holding the **Motion Constraints** data. Absent that data, every vertex falls back to a motion constraint of 1.0.

1. Where it applies, pick the vertex color streams and channels holding the **Backstop Offset** and **Backstop Radius** data. Absent that data, the simulation applies no backstop constraints at all.
![[Amazon Lumberyard cloth modifier setup.]]

1. Pick the **Update** button. **Asset Processor** then reprocesses the asset so it carries the cloth data.

1. Set up the cloth component.

1. From the drop-down list, choose the cloth mesh node.
![[Amazon Lumberyard cloth component.]]

1. Tune the cloth properties until the cloth behaves the way you want. For more information, see [Cloth Component](component-cloth.md).

### View the Cloth Simulation

Within Lumberyard Editor, hit Ctrl+G or click the **Play** button to launch your project.

![[Amazon Lumberyard cloth simulation with the NVIDIA Cloth gem.]]

## Advanced Particle Techniques

### Advanced Particle Techniques

The tools and features covered here are legacy. To make legacy tools available again inside Lumberyard Editor, switch off the CryEntity Removal gem — either from the Project Configurator or via the command line. The Lumberyard Legacy Reference goes deeper on legacy features.

Reach for the following advanced Particle Editor techniques to spawn particles off geometry, build an effect that explodes, preview effects on an animated character, or drive particles from surface properties.

### Emitting Particles from Geometry

Follow these steps to spawn particles from the parent geometry.

**To emit particles from geometry**

1. Build a parent emitter whose `.cgf` mesh asset is set in the **Geometry** input under **Particles**. For more information, see [Creating and Managing Particle Emitters](particle-emitter-creating.md).

1. Add a second emitter as a child of that first one.

1. On the child emitter, within its emitter attributes, set **Spawn Indirection** to **Parent Start**.

1. Set **AttachType** to **Render** and **AttachForm** to **Vertices**.

Now the child's particles emit from its parent's mesh.

![[Image NOT FOUND]]

**Note**
Pick whichever **Attach Type** and **AttachForm** give you the effect you're after.

### Creating Exploding Geometry Particle Effect

Follow these steps to make an effect that instantly bursts into flying chunks.

**To create an exploding geometry particle effect**

1. Make an emitter. In the **Attributes** panel, under **Particles**, set a multipart `.cgf` file on the **Geometry** input.

1. Set **Geometry** in **Pieces** to whichever fits your case: **RandomPieces** or **AllPieces**.

1. Dial in suitable values for **Gravity**, **Speed**, **Rotation Rate**, and others to sell the explosion.

1. Optionally set **Collision** parameters so the pieces are physicalized.

### Attaching Particles to Character Animations for Previewing

Follow these steps to preview your effects on an animated character within your level.

**To attach a particle to an animation**

1. Within Lumberyard Editor, choose **Tools**, **Asset Browser**.

1. From the **Asset Browser**, drag a `.cdf` character asset that carries animations into the Lumberyard Editor viewport, then close the **Asset Browser**.

1. Within the **Entity Inspector**, click **Add Component** and, under **Animation**, select **Simple Animation**.

1. Under **Simple Animation**, use the **+** button to drop in an element, then choose which animation it plays.

1. Open the **Particle Editor** and drag whichever effect you'd like to preview into your level.

1. Back in the **Entity Inspector**, click **Add Component**, then under **Animation** pick **Attachment**.

1. Under **Attachment**, click the target entity picker and choose your character in the viewport.

1. From the joint list, choose a joint name to bind the effect to, and set an offset if needed.

1. From the bottom toolbar, click **AI/Physics** — or hit **Ctrl+G** — so the animation runs and you can preview the effect.

### Generating Particles from Surface Properties

An object's material surface properties let you define the event-driven effects that fire when the object undergoes some event. Such events can be declared either on a render material or on specific pieces and surfaces within a `.cgf` asset.

Many of those properties pin down which particle effects fire on events such as a footstep or a bullet strike. For the effect that should spawn as a geometry piece snaps off an object, fill in these parameters within a Lua script:

**Name**
Names the particle effect to use.

**Scale**
Scales the particle's size up or down.

**Count_scale**
Scales the particle counts up or down.

## Particle Debugging with Console Variables

### Particle Debugging with Console Variables

The console variables below help you monitor and debug particle system problems. For more information, see [Using the Console Window](console-intro.md).

**Particle Console Variables**

| Console Variable | Description | Valid Values |
| --- | --- | --- |
| e_Particles | Activates drawing of particles. | `0` = Off `1` = On (default) |
| e_ParticlesAllowRuntimeLoad | Allows loading of dynamic particle effects at runtime. | `0` = Off `1` = On (default) |
| e_ParticlesAnimBlend | Blends between animated texture frames. | `0` = Off `1` = On (default) `2` = Force |
| e_ParticlesAudio | Toggles audio for particles. | `0` = Off `1` = On (default) |
| e_ParticlesCullAgainstOcclusionBuffer | Culls particles against the occlusion buffer. | `0` = Off `1` = On (default) |
| e_ParticlesCullAgainstViewFrustum | Culls particles against the view frustum. | `0` = Off `1` = On (default) |
| e_ParticlesDebug | Puts the particle counts up on the screen.  Particle debug flags can also be added or removed here. Adding or removing such a flag works from either the **Console** command line or the `.cfg` files: type the console variable, then the flag, then a + or –.  Say you want the `m` flag for memory usage — you would type: e_ParticlesDebug b+ Drop that `m` flag again with: e_ParticlesDebug b- For more information, see [Using the Console Window](console-intro.md). | `0` = Hide basic stats. (default) `1` = Show basic stats. `m` = Show memory usage. `r` = Show reiteration, rejection, and collision stats. `b` = Draw bounding boxes and labels and show bounding box stats. `x` = Show bounding box stats. `d` = Force dynamic bounds and update for all emitters. `c` = Disable clipping against water and visible area bounds. `z` = Freeze the particle system. |
| e_ParticleDumpMemorAfterMapLoad | Specify a value of `1` to dump particle memory after map load. | `0` = Off (default) `1` = On |
| e_ParticlesGI | Applies global illumination to appropriate particle effects. | `0` = Off `1` = On (default) `2` = Force |
| e_ParticleShadowsNumGSMs | Number of global shadow maps (GSM) used for particle shadows. | Default value: `3` |
| e_ParticlesIndexPoolSize | Memory size of index pool between particle and render thread. | Default value: `16` |
| e_ParticlesLightMinColorThreshold | Threshold for minimum particle light color. | Default value: `0` |
| e_ParticlesLightMinRadiusThreshold | Threshold of minimum particle light radius. | Default value: `0` |
| e_ParticlesLights | Allows a light source to be attached to every particle. | `0` = Off `1` = Deferred lights |
| e_ParticlesLightsViewDistRatio | Sets the view distance ratio for particle lights. | Default value: `256` |
| e_ParticlesLod | Multiplier to particle count. | Default value: `0` |
| e_ParticlesMaxDrawScreen | Per-particle ceiling on screen size. A particle hitting this cap fades out even when its lifetime isn't up yet. | Default value: 256 |
| e_ParticlesMaxScreenFill | Screen size maximum of total particles to draw. | Default value: 160 |
| e_ParticlesMinDrawAlpha | Alpha cutoff for rendering particles. | Default value: 0.004 |
| e_ParticlesMinDrawPixels | Per-particle floor on pixel size. A particle hitting this cap fades out even when its lifetime isn't up yet. | Default value: 1 |
| e_ParticlesMotionBlur | Enables motion blur for particles. | `0` = Off `1` = On (default) `2` = Force |
| e_ParticlesObjectCollisions | Enables particle and object collisions for the SimpleCollision parameter. For more information, see [Collision Attribute](particle-editor-reference-collision.md). | `1` = Against static objects only. `2` = Against dynamic objects also. (default) |
| e_ParticlesPoolSize | Particle system pool memory size in KB. | Default value: 16384 |
| e_ParticlesPreload | Enables preloading of all particle effects at the beginning. | Default value: 0 |
| e_ParticlesProfile | Displays particle information on the screen. | `0` = Off (default) `1` = Always show the statistics about particle pool usage. `2` = Disable the warning message when running out of pool memory. |
| e_ParticlesQuality | Specifies the quality of particle detail. | Default value: 4 |
| e_ParticlesShadows | Displays shadows on particles. | `0` = Off `1` = On (default) `2` = Force |
| e_ParticlesShowMainThreadUpdates | Lists the containers that no job updated, along with the reason for each. | Default value: 1 |
| e_ParticlesSoftIntersect | Renders appropriate particles with soft intersection. | `0` = Off `1` = On (default) `2` = Force |
| e_ParticlesSortQuality | Minimum sort quality for new particle insertion. | `0` = Basic (default) `1` = Better `2` = Best |
| e_ParticlesThread | Enables particle threading. | `0` = Off `1` = On (default) |
| e_ParticlesUseLevelSpecificLibs | Allows searching for level-specific version of effects files. | `0` = Off (default) `1` = On |
| e_ParticlesVertexPoolSize | Memory size of vertex pool between particle and render thread. | Default value: 256 |
| e_SkipParticleOcclusion | Bypasses occlusion testing of particles within the occlusion buffer.   They can be small enough that the results wouldn't be reliable anyway. | `0` = Off `1` = On (default) |
| gpu_particle_physics | Enables graphics processing unit (GPU) for physics, if available. | `0` = Off (default) `1` = On |
| g_breakage_particles_limit | Imposes a limit on particles generated during 2D surfaces breaking. | Default value: 160 |
| mfx_ParticleImpactThresh | Impact thread for particle effects. | Default value: 2 |
| r_GPUParticleDepthCubemapResolution | Cubemap resolution that the cubemap depth-collision feature uses for GPU particles. | Default value: 256 |
| r_ParticlesAmountGI | Global illumination (GI) amount for particles without an assigned material. | Default value: 0.15 |
| r_ParticlesDebug | (Advanced) Assesses which on-screen particles could be costing performance. Blue marks the ideal ones; red or white marks those that may be hurting it. | `0` = Off (default) `1` = Display particle screen coverage. Blue = Good Red = Bad `2` = Display particle overdraw.  Blue = Good Red = Bad White = Poor |
| r_ParticlesHalfRes | Enables or forces the render of particles in a half-resolution buffer. | `0` = Off (default) `1` = On `1` = Force |
| r_ParticlesHalfResAmount | Specifies the particle half-resolution buffer to a half or quarter of the screen size. | `0` = Off (default) `1` = Half of screen size `1` = Quarter of screen size |
| r_ParticlesHalfResBlendMode | Specifies which particles can be rendered in half resolution. | `0` = Alpha (default) `1` = Additive |
| r_ParticlesInstanceVertices | Enables instanced-vertex rendering. | `0` = Off `1` = On (default) |
| r_ParticlesRefraction | Enables refractive particles. | `0` = Off `1` = On (default) |
| r_ParticlesSoftIsec | Enables particle soft intersections. | `0` = Off `1` = On (default) |
| r_ParticlesTessellation | Enables particle tessellation for higher quality lighting (DX11 only). | `0` = Off  `1` = On (default) |
| r_ParticlesTessellationTriSize | Sets the particle tessellation triangle screen space size in pixels (DX11 only). | Default value: 16 |
| r_ParticlesVerticePoolSize | Maximum number of particle vertices to support. | Default value: 15360 |
| r_ShadowParticlesAnimJitterAmount | Amount of animated jittering for particle shadows. | Default value: `1` |
| r_ShadowsParticlesJitterAmount | Amount of jittering for particle shadows. | Default value: 0.5 |
| r_ShadowsParticlesKernelSize | Blurs kernel size for particle shadows. Specify higher values for more blur. | `0` = Hard edge Default value: `1` |
| r_ShadowsParticleNormalEffect | Lets a particle's normal and intensity sway its shadow taps, which disrupts shadow lines and evenness. | Default value: 1 |
| sys_spec_particles | A console-variable group that pushes settings onto several console variables at once. Give it a number to swap which particle console-variable group is active. The group numbers, their member console variables, and the values all live in the `sys_spec_Particles.cfg` file under the `lumberyard_version\dev\Engine\Config\CVarGroups` directory. With `sys_spec_particles = 1`, for instance, the console variable picks up whatever group 1 defines in `sys_spec_Particles.cfg`. | N/A |

## Beam Emitter \(CPU\)

### Beam Emitter (CPU)

The **Beam** emitter lays down a run of connected particles all at once, anchored between its origin and a target position you specify. Wave form attributes are also available to shape or animate the beam.

Below are the **Beam** emitter parameters (CPU).

![[Image NOT FOUND]]

**Beam Emitter Parameters for CPU Attributes**

| Parameter | Description |
| --- | --- |
| Beam Lifetime | Sets the beam lifetime, in seconds. You must use this in conjunction with particle lifetime. Valid values: 0+Default value: 1 |
| Target Position | Specifies the XYZ position to set the beam target, offset from the origin. Default value: 0, 0, 15 |
| Random Target Offset | Randomizes the XYZ beam target, offset from the target position. Valid values: anyDefault value: 0, 0, 0 |
| Segment Type | Specifies how each segment generates over the length of the beam. Use Fixed to set the number of segments over the length. Use Length to set the length of each segment over the beam length. Valid values: **Fixed**, **Length**Default value: **Fixed** |
| Segment Count | Defines the number of segments with the Fixed type set. Valid values: 0+Default value: 10 |
| Segment Length | Defines the length of each segment with the Length type set. Valid values: 0+Default value: 5 |
| Texture Shift | Shifts the texture coordinate in the V direction at the specified rate. Valid values: 0+Default value: 0 |
| Up Vector for Waves | Specifies the XYZ vector on which the waveform occurs. Valid values: anyDefault value: 0, 0, 0 |
| Wave Form Source | Specifies the side of the beam from which to generate the waveform. Default value: **Origin** |
| Wave Form Type | Sets the behavior for the waveform. Default value: **None** |
| Wave Phase | Sets the position of the waveform at the specified source. A value of 360 completes one full cycle of the waveform. You can animate the beam waveform by using Emitter Lifetime, Pulse Period, and Strength over Emitter Lifetime in conjunction.  The beam animation is updated when a new one is spawned based on the **Beam Lifetime** parameter. A lower lifetime provides a smoother animation. The following example demonstrates the wave phase parameter: Beam lifetime = .01, Emitter lifetime = 2, Pulse period = 2, Up vector = 1, 0, 0, Wave form type = Sine, wave phase = 180 (with a curve set on **Strength over Emitter Lifetime**), Wave amplitude = 2, Wave frequency = 0.5Valid values: 0+Default value: 0 |
| Wave Amplitude | Sets the strength of the waveform deformation. Valid values: 0+Default value: 0 |
| Wave Frequency | Sets the number of wave cycles over the waveform length. Valid values: 0+Default value: 0 |
| Texture Mapping | Maps the assigned texture to each particle quad or across the trail stream. Default value: **Per Particle** |

**Note**
With only one light source present, some or all particles on **Trail** emitters can render unlit (black). It's most noticeable when the sun is the sole light and the time of day is set to noon. To fix it:
Drop an Environment Probe into the scene to supply indirect lighting. For more information, see [Environment Probe](component-environment-probe.md).
Switch on Environment Probe Lighting for the particle system by giving the Environment Probe Lighting parameter a value. A value of `0.5`, for example, applies the Environment Probe's light at half strength. For more information, see [Lighting Attribute](particle-editor-reference-lighting.md).
