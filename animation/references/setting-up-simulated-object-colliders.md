# Setting Up Simulated Object Colliders, Eye Shader, Geometrybeam Shader, Hair Shader ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Setting Up Simulated Object Colliders; Eye Shader; GeometryBeam Shader; Hair Shader; Shader Reference; Particles Shader; TemplBeamProc Shader.

## Setting Up Simulated Object Colliders

### Setting Up Simulated Object Colliders

The procedure that follows attaches a collider to the spine and to the left arm so the tassel's movement is reined in. With something there to collide against, the tassel won't pass through the actor's body.

**To set up simulated object colliders**

1. In the **Skeleton Outliner**, select the joint or joints to add a simulated object collider to. For this example, use the `C_spine_04_JNT` joint.

1. Right-click what you selected and choose **Simulated object collider**, **Add collider**, **Add capsule**. A shape is generated that marks out the joint's collider area.
**Example**

If a sphere suits your actor better, you can add one of those instead.
![[Add a capsule shape to create a collider area for your skeleton.]]

A simulated object collider ![[Image NOT FOUND]] icon then shows up beside the joint in the **Skeleton Outliner**.

1. In the **Simulated Object Inspector**, size the capsule so it sits a bit beyond the actor's geometry.

For this example, set the **Height** to `0.344` and the **Radius** to `0.162`.
**Example**

The collider takes the joint's name (`C_spine_04_JNT`) by default.
![[Create a simulated object collider for the spine and make changes, so that it's slightly larger than the actor's shape.]]

1. Carry out **Step 1** again for the `L_arm_JNT` joint. That adds a second simulated object collider, this time on the upper-left arm.

1. Run **Step 2** and **3** again to build a collider for the arm.

1. Size the capsule so it conforms to the arm. For this example, enter these values:
   + **Height** to **0.322**
   + **Radius** to **0.081**
   + **Rotation: X** to **180**
   + **Radius: Y** to **89.99**
   + **Radius: Z** to **180**
**Example**

The collider takes the joint's name (`L_arm_JNT`) by default.
![[Create a simulated object collider for the arm and make changes, so that it's slightly larger than the actor's shape.]]

1. In the **Skeleton Outliner**, select the joints that the simulated object colliders are bound to.
**Tip**
Within the render window, clear the first icon (**Solid**) and pick the second (**Wireframe**) to see the capsule colliders.
**Example**

The colliders render purple in the render window. Deselecting the joint turns the collider gray.

With the simulated objects now on the spine and arm, the next step is to add these colliders to the simulated object.
![[View the capsule colliders that you attached to the joints of the actor.]]

1. In the **Simulated Objects** panel, select the simulated object.

1. In the **Simulated Object Inspector**, for **Collides with**, select the available colliders. This lets the simulated object joints (the tassel) collide with the actor's body (the spine and left arm).
**Example**
![[Enable the tassel to collide with the actor's body during an animation.]]

1. In the **Actor Manager**, save the actor. You may need to give Asset Processor a moment to finish processing your changes.

## Eye Shader

### Eye Shader

For rendering lifelike eyes, the Eye shader accounts for the sclera, cornea, iris, and eye-moisture properties.

### Shader Parameters

**Cornea Refraction**
Governs, and can animate, the size of the pupil.
Default value: 0.01

**Cornea Smoothness**
Governs how glossy the cornea reflections are.
At the default, you get smaller, sharper highlights that read as more realistic.
Default value: 1

**Indirect bounce color**
Sets how much color bounces in indirectly. Does nothing while the Physically Based Shading (PBR) model is in use.
Default value: 136,136,136

**Iris Color**
Adjusts the iris color while leaving the eye white untouched.
**Iris Color** lets you vary the eyes between characters that share one texture.
Default value: 187,187,187

**Iris Depth**
Mimics the iris's real form, given that the in-game mesh is shaped like a sphere.
Default value: 0.005

**Iris Shadowing**
Governs iris self-shadowing, which further mimics the iris's real form.
Only sunlight drives this effect; other light sources have no bearing on it.
Default value: 5

**Iris SSS**
Governs how much subsurface scattering (SSS) the iris gets, which softens the shadows. Higher values blur the shading further.
Default value: 0.6

**Sclera SSS**
Governs how much subsurface scattering (SSS) the eye whites get, which softens the shadows. Higher values blur the shading further.
Default value: 0.4

**Depth bias scale**
Sets the overlay mesh's depth bias so it doesn't clip into the eyes.
For this parameter to apply, the **Specular overlay** shader generation parameter must be enabled.
Default value:

**Diffuse occlusion strength**
Governs how strong the occlusion effect on the eyes is.
For this parameter to apply, the **Ambient occlusion overlay** shader generation parameter must be enabled.
Default value: 1

**Specular occlusion strength**
Governs how strong the occlusion effect is on the eyes' specular highlights.
For this parameter to apply, the **Ambient occlusion overlay** shader generation parameter must be enabled.
Default value: 1

### Shader Generation Parameters

**Environment map**
Turns on the environment map as its own separate texture.
When the blending cube map feature isn't used, **Environment map** has to be on and **nearest_cubemap** has to be assigned for the texture's environment.

**Ambient occlusion overlay**
Turns on ambient occlusion overlay rendering.
This has to be on to use the occlusion mesh laid over the eye. That mesh lends the eyes more natural shadowing and ties them into the head.

**Specular overlay**
Turns on the eye water mesh.

## GeometryBeam Shader

### GeometryBeam Shader

Reach for the GeometryBeam shader when you want volumetric light beams carrying dust and turbulence effects.

### Shader Parameters

**Ambience strength**
Governs the overall strength of the beam effect.
Default value: 0.12

**Base UV scale**
Governs how the object's base UV mapping is scaled or tiled.
Default value: 1

**Brightness**
Governs the beam effect's overall brightness.
Default value: 1

**Dust anim speed**
Governs how fast the dust turbulence effect animates, as set by the Specular texture map.
For this parameter to apply, the **Dust Turbulence** shader generation parameter must be enabled.
Default value: 1

**Dust UV rotation**
Alters how the dust turbulence effect is rotated, as set by the Specular texture map.
For this parameter to apply, the **Dust Turbulence** shader generation parameter must be enabled.
Default value: 0

**Dust UV scale**
Sets how the UV mapping for the dust turbulence effect is scaled or tiled, as set by the Specular texture map.
For this parameter to apply, the **Dust Turbulence** shader generation parameter must be enabled.
Default value: 0.6

**End color**
Sets the gradient's end color along the U axis.
Default value: 255,255,255

**Soft intersection factor**
Governs how soft the surface looks where it meets other opaque scene geometry.
Default value: 1

**Start color**
Sets the gradient's start color along the U axis.
Default value: 255,255,255

**Turbulence tiling**
Scales turbulence up, as set by the **Bumpmap** texture map.
For this parameter to apply, the **Dust Turbulence** shader generation parameter must be enabled.
Default value: 1

**Turbulence visibility**
Governs how visible the turbulence is, as set by the bump map texture map.
For this parameter to apply, the **Dust Turbulence** shader generation parameter must be enabled.
Default value: 0.55

**UV vignetting**
Lays a vignetting effect over the edges of the UV map.
For this parameter to apply, the **UV Vignetting** shader generation parameter must be enabled.
Default value: 4

**Vertex alpha fading**
When you fade the edges out via vertex alpha, this slider governs the interpolation curve.
Default value: 0.55

**View dependency factor**
Sets how beams fade in and out based on the camera-facing angle.
A higher value keeps the beam visible longer even when it's nearly 90° to the camera. With smaller values the beam starts to disappear.
Default value: 2

**Volumetric scale**
Governs the volumetric features when shadow receiving is on. It likewise alters the soft shadow radius.
For this parameter to apply, the **Receive Shadows** shader generation parameter must be enabled.
Default value: 0.7

### Shader Generation Parameters

**Dust Turbulence**
Turns on the dust and turbulence overlay. The **Specular** and **Bumpmap** texture map slots also open up under **Texture Maps** for fine-tuning the look.

**Receive Shadows**
Lets sun shadows fall across the light beams, forming volumetric shafts.
It can produce a striking effect, though it may cost you some game performance.

**UV Vignetting**
Turns on vignettes in UV space.

## Hair Shader

### Hair Shader

A dedicated shader for hair and fur, the Hair shader brings varied color, stranding, and animation effects. Hair is fairly tough to render in real time at high quality, owing to its very fine geometry and particular lighting behavior. Depending on the style, you may need a simple scalp plane or a more elaborate shape that captures the hairstyle's volume. Sometimes splitting a hairstyle into several large patches is the better call.

### Shader Parameters

**Alpha Blend Multiplier**
Multiplies the alpha map so that grayscale values rise. Handy for the **Thin Hair** shader generation parameter.
Default value: 1

**Diffuse Wrap**
Lets light filter through the hair, lighting up a broader area.
A tightly woven braid would carry a lower **Diffuse Wrap** value (the hair being very dense), while sparse, loose hair would carry a high **Diffuse Wrap** value.
Default value: 0.5

**Indirect bounce color**
Sets how much color bounces in indirectly.
Default value: 136,136,136

**Secondary Color**
Sets the color and intensity of the secondary specular highlight.
The diffuse color drives the primary highlight color, whereas the secondary highlight tends toward a more neutral color.
Default value: 217,217,217

**Secondary Shift**
Lets the secondary highlight slide across the hair mesh's surface. Be sure it harmonizes with the primary highlight, whose position can't be shifted.
Default value: 0.1

**Secondary Width**
Sets how wide the secondary specular highlight is.
Default value: 1.5

**Shift Variation**
Introduces variation into the shift of the secondary highlight.
Default value: 0

**Soft Intersection**
Governs how the hair alpha-blends against skin or scalp.
Default value: 0

**Strand Width**
Sets how wide the view-aligned hair strands are. A mesh exported from DCC tools for this feature comes out fairly thin. The value acts as a multiplier against the mesh's V coordinate (width) in UV space, which you can use to control strand thickness — for instance, thinner strands toward the border areas.
For this parameter to apply, the **View aligned strands** shader generation parameter must be enabled.
Default value: 0.01

**Thin Hair Threshold**
Sets how alpha blending behaves for screen-space effects like DOF and motion blur. Lower values make the blend harder but may bring artifacts. Higher values soften the blend, though in places the hair can turn into a blurry mess.
The fairly low default handles most gameplay fine, but cinematics may call for hand-tuning. The value then needs to be animated through the scene.
For this parameter to apply, the **Thin Hair** shader generation parameter must be enabled.
Default value: 0.05

**Wind frequency**
Sets how fast the vertices deform.
For this parameter to apply, the **Wind bending** shader generation parameter must be enabled.
Default value: 0

**Wind phase**
Sets the hair animation phase and randomizes how it deforms.
For this parameter to apply, the **Wind bending** shader generation parameter must be enabled.
Default value: 1

**Wind wave0 amp**
Sets the amount, or amplitude, by which the vertices deform.
For this parameter to apply, the **Wind bending** shader generation parameter must be enabled.
Default value: 0

**Wind wave2 amp**
Sets the amount, or amplitude, by which the vertices deform along a different curve.
For this parameter to apply, the **Wind bending** shader generation parameter must be enabled.
Default value: 0

### Shader Generation Parameters

**Vertex Colors**
Turns on vertex colors.

**View Aligned Strands**
Lets the hair strands turn to face the camera on their own.
Since this is a material-wide setting, view-aligned strands add an extra draw call. For more, see the **Strand Width** shader parameter.

**Thin Hair**
For details, see the **Thin Hair Threshold** shader parameter.

**Ambient Cubemap**
Turns on use of the nearest cube map named in the environment map slot for ambient lighting. Keep this on.

**Enforce Tiled Shading**
Makes hair fully subject to tile shading. The effect overrides the global tiled shading settings.
With tiled shading off, a poorly lit scene can leave the hair very dark.
Apply this with care, since tiled shading on hair is usually rather costly.

**Wind bending**
Mimics wind effects. With it on, assorted frequency, phase, and amplitude wind options show up under **Shader Parameters**.

## Shader Reference

### Shader Reference

Lumberyard ships the physically-based rendering (PBR) shaders listed below, which apply real-world physical rules and properties to model how light meets the surface of objects. As a result, game object materials read as realistic in every lighting condition.

**To access a shader**

1. In Lumberyard Editor, click **Tools**, **Material Editor**.

1. From the left tree pane, pick a material to work on.

1. Under **Material Settings**, **Shader**, make your pick.

1. The shader-specific parameters sit under **Shader Params** and the related **Shader Generation Params**.

**Note**
Certain shader parameters only show up once an associated shader generation parameter is turned on. The same holds for some texture map slots (file paths) under **Texture Maps**.

****

| Shader Name | Description |
| --- | --- |
| [Common.Cloud Shader](shader-ref-common-cloud.md) | Use to render 3D clouds that use per-vertex gradient lighting and takes sun color, sky color, and viewer position into account. |
| [DistanceClouds Shader](shader-ref-distanceclouds.md) | Use to render cheap 2D clouds that are distantly placed in a sky scene. |
| [Eye Shader](shader-ref-eye.md) | Use to render realistic eyes that take sclera, cornea, iris, and eye moisture properties into account. Eyelash rendering is done using the [Hair Shader](shader-ref-hair.md). |
| [GeometryBeam Shader](shader-ref-geometrybeam.md) | Use to create volumetric light beams that feature dust and turbulence effects. |
| [Glass Shader](shader-ref-glass.md) | Use to render glass surfaces with various refractive, reflective, ripple, tint, and cracking effects. |
| [Hair Shader](shader-ref-hair.md) | Use to render all hair and fur, imparting different color, stranding, and animation effects. Use to render eyelashes and eyebrows along with the [Eye Shader](shader-ref-eye.md) for realistic eyes. |
| [HumanSkin Shader](shader-ref-humanskin.md) | Use to render skin and it's various physical properties including color, oiliness, pores, stubble, and wrinkles. |
| [Illum Shader](shader-ref-illum.md) | The most common shader - use to create an extremely wide variety of render effects. |
| [LightBeam Shader](shader-ref-lightbeam.md) | Use to create volumetric light beams that feature fog and other atmospheric effects. |
| Monitor Shader | Use to create retro television screen effects such as grain, noise, chroma shift, and interlacing. Useful for in-game displays. |
| NoDraw Shader | Use mainly for physics proxies, this shader does not render selected geometry. |
| [ParticleImposter Shader](shader-ref-particleimposter.md) | Use to create particle effects that are not affected by light and hence do not cast shadows or cause reflections. |
| [Particles Shader](shader-ref-particles.md) | Use to render particle effects for fire, smoke, lightning, sparks, and fog that are affected by light and as such cast shadows and cause reflections. |
| [Sky Shader](shader-ref-sky.md) | Use to render cheap static sky (SkyBox) effects. |
| [SkyHDR Shader](shader-ref-skyhdr.md) | Use to render realistic dynamic sky effects that change based on time of day in the level. |
| [TemplBeamProc Shader](shader-ref-templbeamproc.md) | Use to create cheap fog-like effects for light beams. |
| [Terrain.Layer Shader](shader-ref-terrain-layer.md) | Use for painting and blending terrain texture layers in a level. |
| [Vegetation Shader](shader-ref-vegetation.md) | Use to render trees, bushes, grass, and other vegetation, as well as imparting various bending motion effects. |
| [VolumeObject Shader](shader-ref-volumeobject.md) | Use to render various volumetric objects such as clouds, fog, and smoke, and to impart realistic shading and self-shadowing effects. |
| [Water Shader](shader-ref-water.md) | Use to render the ocean exclusively, and to impart various reflection, ripple, and foam effects. |
| [Waterfall Shader](shader-ref-waterfall.md) | Use to render waterfalls exclusively, and provides layering and tiling, as well as motion effects. |
| [WaterVolume Shader](shader-ref-watervolume.md) | Use to render volumetric bodies of water including lakes, pools, and rivers, and to impart various reflection, ripple, and foam effects. |

## Particles Shader

### Particles Shader

Reach for the Particles shader to draw particle effects — fire, smoke, lightning, sparks, and fog — that light does affect, and which therefore cast shadows and produce reflections.

### Shader Parameters

**Color lookup amplitude**
Sets the color lookup's brightness and multiplier.
For this parameter to apply, the **Color lookup** shader generation parameter must be enabled.
Default value: 1

**Color lookup color phase**
Sets which per-color phase to use.
For this parameter to apply, the **Color lookup** shader generation parameter must be enabled.
Default value: 1

**Global Illumination Amount**
Sets how much global illumination applies.
Default value: 1

**Perturbation amount**
Governs how much deformation is used.
For this parameter to apply, the **Screen space deformation** shader generation parameter must be enabled.
Default value: 0.01

**Perturbation anim speed**
Governs the animation translation speed and frequency applied to the deformation map.
For this parameter to apply, the **Screen space deformation** shader generation parameter must be enabled.
Default value: 0.05

**Perturbation tiling**
Governs how much the deformation tiles.
For this parameter to apply, the **Screen space deformation** shader generation parameter must be enabled.
Default value: 0.5

**Deform amount**
Governs the deformation multiplier.
For this parameter to apply, the **Deformation** shader generation parameter must be enabled.
Default value: 0

**Deform anim speed**
Governs the deformation animation's translation speed and frequency.
For this parameter to apply, the **Deformation** shader generation parameter must be enabled.
Default value: 0

**Deform tiling**
Governs how the deformation tiles.
For this parameter to apply, the **Deformation** shader generation parameter must be enabled.
Default value: 0.1

**Refraction Bump Scale**
Sets the refraction bump scale.
For this parameter to apply, the **Refraction** shader generation parameter must be enabled.
Valid value range: 0 - 2.0
Default value: 0.1

**Soft particles scale**
Governs the softness of soft-particle intersections, for sharper or softer ones.
Default value: 1

**Threshold for writing depth**
Sets the depth-writing threshold.
For this parameter to apply, the **Depth Fixup** shader generation parameter must be enabled.
Default value: 0.05

### Shader Generation Parameters

**Refraction**
Turns on using a bump-map texture as the displacement that drives refraction.

**Refraction Tinting**
Turns on using a color texture to tint the refraction.

**Screen space deformation**
With this on, the **Refraction Normal** texture map slot also opens up under **Texture Maps**.

**Deformation**
With this on, the **Deformation Normal** texture map slot also opens up under **Texture Maps**.

**Color lookup**
Turns on using the color lookup map to apply color lookup. With it on, the **Color Lookup Map** texture map slot also opens up under **Texture Maps**.

**Specular Lighting**
Turns on computing specular lighting alongside diffuse lighting.

**Depth Fixup**
Turns on writing depth for depth of field and post processing.

## TemplBeamProc Shader

### TemplBeamProc Shader

Reach for the TemplBeamProc shader to produce low-cost, fog-style light-beam effects while still controlling the beam's size and how it blends.

### Best Practices

When working with this shader, keep the following recommendations in mind:
+ Enable the **No Shadow** property found under **Advanced**.
+ Dial **Opacity** up to 100%.
+ Drop a plain grayscale texture that has no alpha into the **Diffuse** texture map slot.
+ Because the shader fades out faces rendered at certain angles relative to the camera, assign separate sub-materials to the top plane and the crossing planes so you can govern the visibility angle.

### Shader Parameters

**ColorMultiplier**
Raises or lowers brightness along with blending.
Default value: 1

**EndColor**
Defines the gradient's ending color.
Default value: 255,255,255

**EndRadius**
Defines the effect's radius (in meters) where the object ends.
Default value: 2

**Length**
Tunes how the rendered effect is scaled.
Default value: 10

**OriginalLength**
Defines the length-scaling factor. When **Length** and **OriginalLength** match, the object sits at 100% scale.
Default value: 10

**OriginalWidth**
Defines the width-scaling factor. When **Width** and **OriginalWidth** match, the object sits at 100% scale.
Default value: 1

**Soft intersection factor**
Governs how softly the surface meets other opaque geometry in the scene.
Default value: 1

**StartColor**
Defines the gradient's starting color.
Default value: 255,255,255

**StartRadius**
Defines the effect's radius (in meters) where the object begins.
Default value: 1

**View dependency factor**
Governs how the effect fades in and out according to the facing angle toward the camera.
Larger values keep the effect visible longer even at nearly 90° to the camera; smaller values make it disappear sooner.
Default value: 2

### Shader Generation Parameters

**Noise map**
Turns on a 3D animated noise map that gives the beams pleasing motion. That motion, however, isn't adjustable through any parameter.

**Muzzleflash**
Turns on usage as a muzzle flash effect.
