# Particles Attribute

<a id="source-particles-attribute-physx-best-practices-simulating-physics-behavior-with-the-physx-system-dynamic-joints-with-physx"></a> <a id="source-overview"></a> <a id="source-particles-attribute"></a> <a id="source-particles-attribute-1"></a>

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
