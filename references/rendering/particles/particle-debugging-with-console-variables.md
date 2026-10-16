# Particle Debugging with Console Variables: Particle Debugging with Console Variables

<a id="source-particle-debugging-with-console-variables"></a> <a id="source-particle-debugging-with-console-variables-1"></a>

The console variables below help you monitor and debug particle system problems. For more information, see [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md).

**Particle Console Variables**

| Console Variable | Description | Valid Values |
| --- | --- | --- |
| e_Particles | Activates drawing of particles. | `0` = Off `1` = On (default) |
| e_ParticlesAllowRuntimeLoad | Allows loading of dynamic particle effects at runtime. | `0` = Off `1` = On (default) |
| e_ParticlesAnimBlend | Blends between animated texture frames. | `0` = Off `1` = On (default) `2` = Force |
| e_ParticlesAudio | Toggles audio for particles. | `0` = Off `1` = On (default) |
| e_ParticlesCullAgainstOcclusionBuffer | Culls particles against the occlusion buffer. | `0` = Off `1` = On (default) |
| e_ParticlesCullAgainstViewFrustum | Culls particles against the view frustum. | `0` = Off `1` = On (default) |
| e_ParticlesDebug | Puts the particle counts up on the screen.  Particle debug flags can also be added or removed here. Adding or removing such a flag works from either the **Console** command line or the `.cfg` files: type the console variable, then the flag, then a + or –.  Say you want the `m` flag for memory usage — you would type: e_ParticlesDebug b+ Drop that `m` flag again with: e_ParticlesDebug b- For more information, see [Using the Console Window](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/console-intro.md). | `0` = Hide basic stats. (default) `1` = Show basic stats. `m` = Show memory usage. `r` = Show reiteration, rejection, and collision stats. `b` = Draw bounding boxes and labels and show bounding box stats. `x` = Show bounding box stats. `d` = Force dynamic bounds and update for all emitters. `c` = Disable clipping against water and visible area bounds. `z` = Freeze the particle system. |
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
| e_ParticlesObjectCollisions | Enables particle and object collisions for the SimpleCollision parameter. For more information, see [Collision Attribute](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/particle-editor-reference-collision.md). | `1` = Against static objects only. `2` = Against dynamic objects also. (default) |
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
