# Lightbeam Shader, Particleimposter Shader, Scopes Shader, Sky Shader ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: LightBeam Shader; ParticleImposter Shader; Scopes Shader; Sky Shader; SkyHDR Shader; Terrain\.Layer Shader; VolumeObject Shader; Water Shader; Waterfall Shader; Creating a Dynamic Daytime Sky; Adding Sky Effects; Creating a Dynamic Night Sky; Applying Skybox Materials to a Skybox; Creating Skybox Materials; Switching Skyboxes with the Script Canvas Editor.

## LightBeam Shader

### LightBeam Shader

Fog-like volumetric and atmospheric effects for light beams come from the LightBeam shader. It works only on light entities. To put it to use, make a Projector Light component and drop the shader into the material slot.

### Shader Parameters

**Fade Distance**
Sets the distance over which the effect should fade in and out.
For this parameter to apply, the **Use Falloff** shader generation parameter must be enabled.
Default value: 200

**Fade Scale**
Scales how much fading happens at the set distance.
For this parameter to apply, the **Use Falloff** shader generation parameter must be enabled.
Default value: 100

**Global Density**
Governs how thick or dense the fog effect is.
Default value: 1

**Jitter Scale**
Governs how much the shadow jitters. Use it to smooth shadow artifacts, trading away some shadow accuracy.
Default value: 10

**Noise Contrast**
Sets the contrast level of the noise effect.
For this parameter to apply, the **Noise map** shader generation parameter must be enabled.
Default value: 1

**Noise Coord Scale**
Scales the noise. Applies across shadow and projector UVs.
For this parameter to apply, the **Noise map** shader generation parameter must be enabled.
Default value: 0.005

**Noise Dir X**
Sets how the noise travels along the x-axis.
For this parameter to apply, the **Noise map** shader generation parameter must be enabled.
Default value: 1

**Noise Dir Y**
Sets how the noise travels along the y-axis.
For this parameter to apply, the **Noise map** shader generation parameter must be enabled.
Default value: 0

**Noise Dir Z**
Sets how the noise travels along the z-axis.
For this parameter to apply, the **Noise map** shader generation parameter must be enabled.
Default value: 0

**Noise Speed**
Governs how fast the noise travels.
For this parameter to apply, the **Noise map** shader generation parameter must be enabled.
Default value: 5

### Shader Generation Parameters

**Noise map**
Turns on a 3D, procedurally-generated noise map.

**Use Falloff**
Activates the **Fade**-type shader parameters for tuning the visual fall-off.

**Extra Sampling**
Cuts aliasing at the cost of slightly pricier rendering.

## ParticleImposter Shader

### ParticleImposter Shader

Use the ParticleImposter shader for particle effects that light leaves untouched, so they neither cast shadows nor produce reflections.

## Scopes Shader

### Scopes Shader

Optical effects for binoculars, telescopes, and weapon sight scopes are what the Scopes shader renders.

### Shader Parameters

**Fake glow amount**
Sets how much fake glow there is.
For this parameter to apply, the **Reflex sight new** shader generation parameter must be enabled.
Default value: 0.25

**Fresnel Bias**
Sets how much fresnel bias there is.
For this parameter to apply, the **Scope zoomed refraction** shader generation parameter must be enabled.
Default value: 1

**Fresnel Scale**
Sets how much fresnel scaling there is.
For this parameter to apply, the **Scope zoomed refraction** shader generation parameter must be enabled.
Default value: 1

**Hologram depth**
Sets the hologram's depth.
For this parameter to apply, the **Use halo sight depth** shader generation parameter must be enabled.
Default value: 2

**Holographic noise scale**
Sets the holographic noise scale.
For this parameter to apply, the **Reflex sight new** shader generation parameter must be enabled.
Default value: 0

**Noise bias**
Sets the noise bias.
For this parameter to apply, the **Reflex sight new** shader generation parameter must be enabled.
Default value: 1

**Noise scale**
Sets the noise scale.
Default value: 0.75

**Object space UV usage**
Sets how much object space gets used.
Default value: 0

**Refraction Bump Scale**
Sets how much the refraction bumpiness scales.
Default value: 0

**Scope color multiplier**
Sets the scope color multiplier.
Default value: 160

**Scope scale**
Sets the scope scale.
Default value: 4

### Shader Generation Parameters

**Reflex sight**
Use for reflex-style weapon sights. With it on, the **Diffuse** texture map slot under **Texture Maps** also opens up.

**Reflex sight new**
Use for the newer reflex-style weapon sights. With it on, the **Diffuse** texture map slot under **Texture Maps** also opens up.

**Scope zoomed refraction**
Use to generate light refraction effects on zoomed-in scopes.

**Use halo sight depth**
Used on holographic-style weapon sights that carry a depth-field modifier.

**Thermal vision scope**
Use to generate thermal color effects on night-use scopes.

## Sky Shader

### Sky Shader

For performance-optimized static sky (SkyBox) effects, render with the Sky shader.

### Shader Parameters

**Indirect bounce color**
Lays an extra color tint over the reflection.
Default value: 136,136,136

**SSS Index**
Subsurface Scattering Index
Default value: 0

## SkyHDR Shader

### SkyHDR Shader

Apply the SkyHDR shader when you want a believable dynamic sky whose look shifts with a level's time of day.

### Shader Parameters

**Indirect bounce color**
Layers an additional color tint over the reflection.
Default value: 136,136,136

**SSS Index**
The Subsurface Scattering Index.
Default value: 0

### Shader Generation Parameters

**No moon**
Strips the moon out of the dynamic sky.

**No night sky gradient**
Strips out the full day-to-night gradient effect for the dynamic sky.

**No day sky gradient**
Strips out the full daytime gradient effect for the dynamic sky.

## Terrain\.Layer Shader

### Terrain.Layer Shader

The Terrain.Layer shader handles painting and blending terrain texture layers across a level. Alongside a bump map and a high-passed diffuse map, it also needs a height map with either offset bump mapping (OBM) or parallax occlusion mapping (POM) turned on. The height map drives how the materials blend; for instance, with pebbles on one material and dirt on another, you might want the pebbles to clearly stand apart from the dirt.

Keep these usage notes in mind for this shader:
+ The Detail normals texture isn't supplied externally — Lumberyard generates it in code.
+ Until you drop a texture into the **Decal** slot, the **Decal** parameters stay hidden under **Shader Params**. The **Decal Bumpmap** slot likewise shows up once you do this.
+ Put flow map textures in the **Detail** slot.

### Shader Parameters

**Blend Factor**
Adjusts how visible the blended layer is. Requires a height map. You must first enable the **OBM** or **OBM** shader generation parameter.
Default value: 0

**Blend Falloff**
Adjusts the blend falloff. Requires a height map. You must first enable the **OBM** or **OBM** shader generation parameter.
Default value: 1

**Detail bump scale**
You must first enable the **Detail mapping** shader generation parameter.
Default value:

**Detail gloss scale**
You must first enable the **Detail mapping** shader generation parameter.
Default value:

**DetailTextureStrength**
Sets how strong the diffuse map is, which governs how much detail texture shows through over the layer texture. Raise the value and only your Diffuse map remains visible.
Default value: 1

**Height bias**
You must first enable the **POM** shader generation parameter.
Default value: 0.5

**Indirect bounce color**
Sets how much color is bounced indirectly.
Default value: 136,136,136

****

Default value:

**OBM Displacement**
You must first enable the **OBM** shader generation parameter.
Default value: 0.01

**POM Displacement**
You must first enable the **POM** shader generation parameter.
Default value: 0.01

**Self shadow strength**
You must first enable the **POM** shader generation parameter.
Default value: 3

### Shader Generation Parameters

**Offset bump mapping (OBM)**
Applies offset bump mapping. Needs a height map (_displ format).

**Detail mapping**
Applies detail mapping.

**Parallax occlusion mapping (POM)**
Applies parallax occlusion mapping. Needs a height map (_displ format).

## VolumeObject Shader

### VolumeObject Shader

Lumberyard's VolumeObject shader draws volumetric clouds complete with believable shading and self-shadowing.

Beyond its own shader parameters, the **Time of Day Editor**'s [**Cloud Shading** parameters](weather-clouds-shading.md) can also influence how VolumeObject renders. Turn that off by clearing **Use TOD Settings** within the [Shader Generation Parameters](#shader-ref-volumeobject-shader-generation-parameters).

### Shader Parameters

Global Density
Sets how thick the clouds look.
Default value: `1`

### Shader Generation Parameters

**Soft Intersections**
Improves transparency against opaque scene geometry. Apply this one sparingly, since it raises pixel shading cost.

**Back Lighting**
Turns on back lighting for volume objects, so the silhouette glows faintly when seen against the sun.

**Jittering**
Turns on jittering for volume objects.

**Soft Jittering**
Softens how the jittering reads on volume objects.

**Use TOD Settings**
Turns on time of day (TOD) settings.

## Water Shader

### Water Shader

The Water shader is a purpose-built shader meant solely for rendering the ocean, supplying assorted reflection, ripple, and foam effects. Switch to the [VolumeObject Shader](shader-ref-volumeobject.md) for lakes, rivers, and other bodies of water.

### Shader Parameters

**Crest Foam Amount**
Controls how much foam shows up at a wave's crest. Use it only for FFT-displaced ocean at the Very High Spec setting. You must first enable the **Foam** shader generation parameter.
Default value: 1

**Detail Normals scale**
Controls normal scale.
Default value: 0.5

**Detail Tiling**
Controls the detail bump tiling of the waves.
Default value: 2.5

**Fake camera speed**
Makes the water surface scroll through world-space, giving the illusion that an object sitting still in the ocean is actually traveling through it. You must first enable the **Fake camera movement** shader generation parameter.
Default value: 0

**Foam Amount**
Acts as a multiplier for foam. You must first enable the **Foam** shader generation parameter.
Default value: 1

**Foam soft intersection**
Much like soft intersection, except it blends foam across intersection regions. You must first enable the **Foam** shader generation parameter.
Default value: 0.75

**Foam tiling**
Controls how much the foam tiles. You must first enable the **Foam** shader generation parameter.
Default value: 12

**Fresnel gloss**
The gloss of the Fresnel effect.
Default value: 0.9

**Gradient scale**
Gives the waves a choppier look.
Default value: 0.1

**Height scale**
Controls the height map scale used to approximate parallax mapping.
Default value: 0.2

**Normals scale**
Controls the overall normals scale.
Default value: 1.25

**Rain ripples tiling**
Controls how rain ripples tile.
Default value: 1

**Reflection bump scale**
Bump scale for the reflection map.
Default value: 0.1

**Reflection scale**
Controls the real-time reflection map multiplier, or the cube map multiplier, for water volumes.
Default value: 1

**Ripples normals scale**
Controls the dynamic ripples normals scale.
Default value: 1

**Soft intersection factor**
Controls how softly the water meets geometry.
Default value: 1

**SSS scale**
Controls the SSS scale.
Default value: 2

**Tiling**
Controls how the wave bump tiles.
Default value: 10

**Watervol flow speed**

Default value:

****
Controls the flow speed of the water-volume flow map. You must first enable the **Water Volume flow** shader generation parameter.
Default value: 10

### Shader Generation Parameters

**Water Volume flow**
Turns on water flow along UVs.

**Water Volume**
Turn this parameter off to use the Water shader.

**Sunshine**
Turns on sunshine effects across the ocean surface.

**Fake camera movement**
Turns on fake camera movement for ocean scenes.

**No refraction bump**
Turns off the refraction bump.

**Foam**
Turns on foam across the ocean surface.

## Waterfall Shader

### Waterfall Shader

The Waterfall shader is reserved for waterfalls and delivers layering, tiling, and motion effects.

### Shader Parameters

**Alpha blend multiplier**
Supplies a multiplier value for alpha blending.
Default value: 1

**Foam deform**
Warps the foam texture by a multiplier driven by the bump map texture. You must first enable the **Foam** shader generation parameter.
Default value: 0.025

**Foam multiplier**
Supplies a multiplier value for the foam texture. You must first enable the **Foam** shader generation parameter.
Default value: 1

**Fresnel bias**
The Fresnel bias.
Default value: 0.25

**Layer0 bump scale**
Scales the first layer's bump map texture.
Default value: 2

**Layer0 speed**
Sets how fast the first layer's texture rolls.
Default value: 1

**Layer0 tiling**
Sets the first layer's texture tiling amount.
Default value: 1

**Layer1 bump scale**
Scales the second layer's bump map texture.
Default value: 1

**Layer1 speed**
Sets how fast the second layer's texture rolls.
Default value: 2

**Layer1 tiling**
Sets the second layer's texture tiling amount.
Default value: 2

**Reflect amount**
Sets the reflection amount drawn from the environment map. You must first enable the **Environment map** shader generation parameter.
Default value:

**Refraction bump scale**
Scales the refraction effect taken from the bump map texture.
Default value: 0.01

**Sun multiplier**
Supplies a multiplier value for sun shading. You must first enable the **Sun shading** shader generation parameter.
Default value: 1

### Shader Generation Parameters

**Environment map**
Turns on use of an environment map as a separate texture.

**Sun shading**
Turns on sunlight shading effects.

**Foam**
Turns on foam rendering, drawing from the diffuse texture.

## Creating a Dynamic Daytime Sky

### Creating a Dynamic Daytime Sky

For a dynamic daytime sky, you fine-tune assorted sun parameters, atmospheric properties, the sun ray effect, and sun shadows. Dynamic skies rely on the [SkyHDR Shader](shader-ref-skyhdr.md).

When you instead use a static sky (SkyBox), which relies on the [Sky Shader](shader-ref-sky.md), every property and parameter listed in the topics below is disregarded.

**Topics**
+ [Setting Daytime Atmospheric Effects](sky-day-atmosphere.md)
+ [Setting Sun Parameters and Console Variables](sky-day-sun-params.md)
+ [Adding Sun Rays](sky-day-sun-rays.md)
+ [Setting Sun Shadow Settings](sky-day-sun-shadows-params.md)
+ [Adding Cascaded Sun Shadows](sky-day-sun-shadows-cascade.md)

## Adding Sky Effects

### Adding Sky Effects

**Topics**
+ [Creating a Dynamic Daytime Sky](sky-day-intro.md)
+ [Creating a Dynamic Night Sky](sky-night-intro.md)
+ [Creating Time of Day Sky Effects](sky-tod-intro.md)
+ [Creating Static Skyboxes](sky-skyboxes-intro.md)
+ [Time of Day Parameters](sky-tod-parameters.md)

Believable skies come from configuring sun, moon, atmospheric, and time-of-day effects. There are two kinds of sky you can build: dynamic and static.

Dynamic skies render their realistic effects through the [SkyHDR Shader](shader-ref-skyhdr.md).

The two main tools for crafting a level's various sky effects are the Time of Day Editor and the Sun Trajectory Tool, shown here:

![[Time of Day Editor]]

![[Sun Trajectory Tool]]

## Creating a Dynamic Night Sky

### Creating a Dynamic Night Sky

For a dynamic nighttime sky, you fine-tune assorted horizon, moon, and stars settings. Dynamic skies rely on the [SkyHDR Shader](shader-ref-skyhdr.md).

Every property and setting in the topics below is disregarded when a static sky (SkyBox) is in use.

**Topics**
+ [Setting Nighttime Atmospheric Effects](sky-night-atmosphere.md)
+ [Setting Moon Parameters](sky-night-moon-params.md)

## Applying Skybox Materials to a Skybox

### Applying Skybox Materials to a Skybox

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Follow these steps to put a skybox material onto a skybox.

**To apply a skybox material to a skybox**

1. From Lumberyard Editor, open **Tools**, **Material Editor**.

1. Within the **Material Editor**, pick an existing skybox material from the tree pane or make a new one.

1. Beneath **Material Settings**, pick **Sky** from the **Shader** drop-down list.

1. Beneath **Texture Maps**, for the **Diffuse** texture, pick one of the three skybox textures you made.

1. From Lumberyard Editor, open **Tools**, **Rollup Bar**.

1. In the **Rollup Bar**, on the **Terrain** tab, click **Environment**.

1. Beneath **SkyBox**, click the browse (**..**) button to select a fresh material for the **Material** parameter.
![[Image NOT FOUND]]

1. In the **Material Editor**, pick a material that relies on the **Sky** shader.

1. Head back to the **SkyBox** settings within the **Rollup Bar** and click the assign (**<**) button to push the chosen material onto the skybox.

1. (Optional) Set up the parameters below:
   + **Material low spec** – Pick the skybox material shown at low resolution.
   + **Angle** – Give the angle by which to rotate the skybox.
   + **Stretching** – Give how much to stretch the skybox texture so the horizon line shrinks.

1. Close the **Material Editor**.

## Creating Skybox Materials

### Creating Skybox Materials

A Lumberyard skybox has 5 faces. Faces 1 through 4 form the walls of the box, while face 5 forms the top. Lumberyard skyboxes have no bottom.

Three textures, each following a set naming convention, cover the box's faces:

1. `skybox_12.tif`

1. `skybox_34.tif`

1. `skybox_5.tf`

The suffix on each name tells you which faces of the box that texture maps onto.

Any image editor works for authoring a skybox texture. This example was built in Adobe Photoshop following these specs:
+ The source sky image is authored at 8192 x 1024.
+ The image carries 16 bits per channel to keep the sky's gradients smooth.
+ The image is split into four sections of 2048 x 1024 each (for illustration).

The numbers stand for each skybox face the texture maps onto. Faces 1 and 2 become `skybox_12.tif`, and faces 3 and 4 become `skybox_34.tif`.

![[Image NOT FOUND]]

A separate texture handles the top of the example sky. The numbers indicate which edge of the texture maps to which side, which matters for keeping texture seams under control. Name this 2048 x 2048 texture `skybox_5.tif`.

![[Image NOT FOUND]]

Merging faces 1 and 2 into one texture (`skybox_12.tif`) requires flipping face 2 horizontally. Merging faces 3 and 4 into one texture (`skybox_34.tif`) requires flipping face 4 horizontally. The result is two 2048 x 2048 textures.

![[Image NOT FOUND]]

**To prepare the skybox textures for Lumberyard**

1. Go to the folder holding your newly created textures.

1. Right-click each texture and pick **RC Open Image**.
**Note**
Should **RC Open Image** be missing, install RC Shell Commands through the Lumberyard Setup Assistant. See [Using Lumberyard Setup Assistant to Set Up Your Development Environment](lumberyard-launcher-intro.md) for more details.

1. In the texture dialog box, beneath **Preset**, pick **SkyboxHDR** from the drop-down list. Click **OK**. Doing so writes a text file (`imagename.exportsettings`) that Lumberyard reads to compile the texture properly.

1. If you're on source control, check in every image along with its `.exportsettings` files. Skip that and the scene won't render the same way for everyone working on the project.

## Switching Skyboxes with the Script Canvas Editor

### Switching Skyboxes with the Script Canvas Editor

With the **Script Canvas** editor you can author a script that swaps the skybox material.

**To switch skyboxes with a script**

1. From Lumberyard Editor, open **Tools**, **Script Canvas**.

1. In the **Script Canvas** editor, pick **File**, **New Script**.

1. Right-click the canvas, then search for and add these nodes:
   + **On Graph Start**
   + **[Load by Name](material-load-by-name-node.md)**
   + **[Set Skybox Material](set-sky-box-material.md)**

1. Build out your script as follows:

1. Grab the **Out** pin on **On Graph Start** and drag a wire to the **In** pin on **Load By Name**.

1. For the **Material Name** parameter, give the path to the material the skybox should use. See [Finding the Material Name](finding-materials-by-name.md) for more details.

1. Grab the **Out** pin on **Load By Name** and drag a wire to the **In** pin on **Set Skybox Material**.

1. Grab the **Material** pin on **Load By Name** and drag a wire to the **Material** pin on **Set Skybox Material**.
**Example**
![[Switch the skybox material with the Script Canvas editor.]]

1. Save the script and bind it to an entity carrying the **[Script Canvas](component-script-canvas.md)** component.

1. Close the **Script Canvas** editor.

## See also

- [Water Volume](water-volume.md)
