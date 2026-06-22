# Using The Screen Fader Effect, Using The Curve Editor In The Particle Editor, Finding The Texture Name, Gameeffect Gem ...

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using the Screen Fader Effect; Using the Curve Editor in the Particle Editor; Finding the Texture Name; GameEffect Gem; Configuring the Lightning Arc; Maestro Gem; NullVR Gem; PhysX Debug; Rain Gem; Snow Gem; Render to Texture; Building DirectX 12 Supported Applications; Generating Stars \.dat File; Toon Shading \(Experimental Feature\); Understanding Water Properties.

## Using the Screen Fader Effect

### Using the Screen Fader Effect

The screen fader effect gives you control over every screen fade property, the fade's duration included, along with the color or texture the fade uses.

Multiple screen fader effects can be stacked; several screen faders render at the same time, ordered by post effect group priority. Screen fader effects don't blend their parameters across layers.

The example below shows how the screen fader effect is used inside an `.xml` file:

```
<PostEffectGroup priority="2" hold="1">
    <Effect name="ScreenFader">
        <Param name="Enable" floatValue="1.0"/>
        <Param name="FadeInTime" floatValue="2.5"/>
        <Param name="FadeOutTime" floatValue="1.0"/>
        <Param name="ScreenCoordinates" vec4Value="0.0,0.0,1.0,1.0"/>
        <Param name="FadeColor" vec4Value="0.2,0.7,0.7,0.5"/>
        <Param name="TextureName" stringValue="textures/StyleTown/_dev_Blue_Light.tif"/>
    </Effect>
</PostEffectGroup>
```

### Parameters

These are the parameters you can set:

**Enable**
Controls whether the ScreenFader runs for the post-processing effect group.
Valid values: `0` = Disable | `1` = Enable

**FadeInTime**
How long, in seconds, the screen fader takes to fade in once it's enabled.

**FadeOutTime**
How long, in seconds, the screen fader takes to fade out once it's disabled.

**ScreenCoordinates**
Sets the rectangle the screen fader renders into. Give the coordinates as (Left, Top, Right, Bottom). A fullscreen quad, for instance, is `(0.0, 0.0, 1.0, 1.0)`, while a quad covering half the screen is `(0.0, 0.0, 0.5, 1.0)`.
Valid values: `0.0 - 1.0`

**FadeColor**
Tints the quad by multiplying the color against the chosen texture. With no texture set, the quad renders as a flat color.

**TextureName**
Path of the texture the screen fader uses.

## Using the Curve Editor in the Particle Editor

### Using the Curve Editor in the Particle Editor

Reach for the ****Curve Editor**** when you want attribute values to vary across the emitter and particle lifetimes. **Strength Over Emitter Life** becomes available only once the emitter lifetime exceeds zero.

(Figure: Curve Editor in the Particle Editor.)

**To edit the curves**

1. Within the ****Curve Editor****, add a key by double-clicking somewhere along the curve timeline.

1. Drag the keyframe to whatever value and shape you want.

## Finding the Texture Name

### Finding the Texture Name

****

| --- |
| The tools and features referenced on this page are legacy. To keep using legacy tools in Lumberyard Editor, turn off the CryEntity Removal gem by way of the Project Configurator or the command line. For background on legacy features, consult the Lumberyard Legacy Reference. |

Nodes in the **Script Canvas** editor can reference textures by name. That name is usually the path that starts at the top asset directory.

**To find the texture name**

1. From Lumberyard Editor, open **Tools**, **Asset Browser**.

1. Within the **Asset Browser**, browse to the texture file.

1. Right-click that texture file and pick **Copy Path to Clipboard**, which puts the file's path on the clipboard.

1. Trim away the leading portions of the path to arrive at the texture name.

**Examples**

| Asset Location | Copied Path | Path to Delete | Texture Name to Reference |
| --- | --- | --- | --- |
| Project | lumberyard_version\dev\SamplesProject\textures\defaults\white.tif | lumberyard_version\dev\SamplesProject\ | textures\defaults\white.tif |
| Gem | lumberyard_version\dev\Gems\Rain\Assets\Textures\Rain\rainfall.tif | lumberyard_version\dev\Gems\Rain\Assets\ | Textures\Rain\rainfall.tif |
| Editor | lumberyard_version\dev\Editor\Plugins\ParticleEditorPlugin\defaults\feather01.tif | lumberyard_version\dev\ | Editor\Plugins\ParticleEditorPlugin\defaults\feather01.tif |
| Engine | lumberyard_version\dev\Engine\textures\skys\night\half_moon.tif | lumberyard_version\dev\Engine\ | textures\skys\night\half_moon.tif |

## GameEffect Gem

### GameEffect Gem

Core building blocks for authoring and driving the Lightning Arc Gem's visuals are what the Game Effect System Gem supplies. Because the [Lightning Arc Gem](gems-system-gem-lightning-arc.md) leans on it, installing that gem means installing the Game Effect System Gem too. No other Lumberyard gem relies on the Game Effect System Gem.

## Configuring the Lightning Arc

### Configuring the Lightning Arc

The lightning arc entity's properties are yours to set — restricting the arc to outdoors, switching wind effects on or off, introducing delays and variation between arcs, and so on. Picking among the different presets also lets you fine-tune exactly what sort of arc gets generated.

**To configure lightning arc entity parameters and properties**

1. In the **Perspective** viewport, pick the lightning arc entity you intend to configure.

1. Underneath **Entity Params** and **Entity Properties**, tick or untick the check boxes for the effects you want.

**Lightning Arc Entity Properties**

| Properties | Description |
| --- | --- |
| Active | Activates the effect |
| Render |  |
| ArcPreset | Sets the specified arc preset defined in the lightningarceffects.xml file as explained in [Customizing a Lightning Arc Preset](gems-system-gem-lightning-arc-presets.md). |
| Timing |  |
| Delay | Sets the delay time between arcs |
| DelayVariation | Sets the variation of the delay based on the delay time |

## Maestro Gem

### Maestro Gem

Lumberyard's cinematic sequence system is powered by the Maestro gem. That system lets you build cutscenes with the Track View and output them as a frame sequence and/or a movie, both inside the editor and while the game runs.

![[The Maestro gem enables Lumberyard to use the cinematics system with the Track View.]]

**Note**
Every new Lumberyard project needs the Maestro gem, and it ships enabled.

For more information, see [Create cinematic sequences](cinematics-intro.md).

## NullVR Gem

### NullVR Gem

The NullVR gem lets you push your level through the head-mounted display (HMD) framework even with no VR device plugged in — which makes it handy for debugging VR graphics.

It ranks below the other VR gems and their devices in priority. So if some other VR gem is on and its matching VR device is connected, the HMD framework goes with that gem instead. NullVR kicks in only when no other VR gem is enabled and no VR device is attached.

While Lumberyard is running on NullVR, the console shows:

```
[HMD][Null] - Null Device
```

### Console Variables

Turning the NullVR Gem on makes a handful of console variables available. They only do anything while NullVR is actually in use — that is, no other VR gem is on and no other VR device is connected.

**Note**
The defaults listed below were taken from Vive as of this writing.

`hmd_null_aspectRatio`
Aspect ratio of the null VR implementation.
Default: 0.9

`hmd_null_eyeOffsetX`
Eye X offset (horizontal distance).
Default: -0.0346999988

`hmd_null_fov`
The field of view in radians. Can be updated at runtime.
Default: 1.91986

`hmd_null_fovH`
The field of view height in radians. Used on start.
Default: 1.84633982

`hmd_null_fovV`
The field of view width in radians. Used on start.
Default: 1.94590104

`hmd_null_frustumPlane_horizontalDistance`
Frustum plane horizontal distance.
Default: -0.0701720715

`hmd_null_frustumPlane_verticalDistance`
Frustum plane vertical distance.
Default: -0.00206005573

`hmd_null_renderHeight`
The height of the render texture in pixels. Set once on start.
Default: 1680

`hmd_null_renderWidth`
The width of the render texture in pixels. Set once on start.
Default: 1512

## PhysX Debug

### PhysX Debug

Debug visualizations for your PhysX scene geometry — the **[PhysX Collider](component-physx-collider.md)**, the **[PhysX Rigid Body](component-physx-rigid-body-physics.md)** component, and the like — are what the PhysX Debug gem delivers.

Punch in console variables or reach for the **ImGui** tool and the PhysX debug lines become visible in both editor and game modes. The gem pulls straight from PhysX to render a culled view — trimmed by how near things are to the camera — of the simulated world as it happens.

Within editor mode it draws the PhysX shapes that fall inside a set distance of the viewport camera. Within game mode it leans on whichever camera is active to render a culled view of the PhysX scene.

![[PhysX Debug gem in Lumberyard.]]

This gem includes the following features:
+ Debug rendering of physics geometry — collision primitives, terrain, shapes, and forces among them.
+ Control by way of console variables, the PhysX settings menu, and the **ImGui** tool.
+ Frustum culling of the visualization.
+ Hooks into and control of the PhysX visual debugger through that third-party visual debugger tool.
+ Proximity-driven debug visualizations of collision meshes.

**Note**
This behaves much like the legacy `p_draw_helpers=1` console variable.

The PhysX Debug gem won't enable until the [PhysX](gems-system-gem-physx.md) and ImGui gems are on first.

For more information, see [Debugging PhysX](debugging-physx.md).

## Rain Gem

### Rain Gem

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

Use the Rain Gem to bring believable rain to your levels — drops, puddles, mist, wet-looking surfaces, and splashes all included. The steps for switching it on appear in [Add modular features and assets with Gems](gems-system-gems.md).

Built as a game object extension, the gem preloads every texture named in `raintextures.xml` as it initializes.

![[Image NOT FOUND]]

**Note**
Keep just one Rain entity in any given scene.

### Placing Rain

By editing its properties you can tune rain to a level — puddle quantity, the strength and frequency of puddle ripples, how heavy the rain is, the size and fall speed of the drops, and more.

**To add rain to your level**

1. In the **Rollup Bar**, click **Entity**.

1. Under **Browser**, expand **Environment**.

1. Drag the **Rain** entity into your scene.

### Configuring Rain

The rain's settings are adjusted under **Entity Params** and **Entity Properties**.

**Rain Entity Properties**

| Properties | Description |
| --- | --- |
| Amount | Sets overall amount of the rain entity's various effects |
| DiffuseDarkening | Sets the degree to which the rain darkens the surface diffuse |
| DisableOcclusion | Turns off checking whether an object is under cover and should be occluded from rain |
| Enabled | Toggles the rain effect |
| IgnoreVisareas | Continue to render rain when player is inside a vis area |
| PuddlesAmount | Sets the size and number of puddles that the rain creates |
| PuddlesMaskAmount | Sets the strength of the puddle mask to balance different puddle results |
| PuddlesRippleAmount | Sets the height and frequency of ripples in rain puddles |
| Radius | Sets the area on which rain falls |
| RainDropsAmount | Sets the number of rain drops |
| RainDropsLighting | Sets the brightness of the rain drops |
| RainDropsSpeed | Sets the rate at which rain falls |
| SplashesAmount | Sets the degree of splashing on a surface |

### Using Console Variables for Rain

The console variables below apply to the rain entity.

**Rain Entity Console Variables**

| Variable | Description |
| --- | --- |
| r_Rain | Enables rain rendering |
| r_RainAmount | Sets rain amount |
| r_RainDistMultiplier | Multiplier for the rain layer's distance from the camera |
| r_RainDropsEffect | Enables rain drops effect |
| r_RainIgnoreNearest | Disables the layer showing the reflection of objects in rainy or wet areas nearest objects |
| r_RainMaxViewDist | Sets the maximum distance at which rain is visible |
| r_RainMaxViewDist_Deferred | Sets maximum distance (in meters) at which the deferred rain reflection layer is visible |
| r_RainOccluderSizeThreshold | Blocks rain for objects bigger than this value |

### Using the Rain Sample

Combining the Rain, Clouds, and LightningArc gems, the Rain Sample shows off rain as an environmental special effect (FX) within a level. Its Lightning entity, supplied by the LightningArc gem, demonstrates how lightning FX can heighten a storm with flashes and the occasional bolt striking the ground, while the clouds are switched on to show how they populate the scene.

![[Image NOT FOUND]]

## Snow Gem

### Snow Gem

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

The Snow Gem brings convincing snow to your levels, covering both falling snowflakes and surface effects like accumulating snow. The procedure for enabling it lives in [Add modular features and assets with Gems](gems-system-gems.md).

**Note**
Keep just one **Snow** entity in any scene.

![[Image NOT FOUND]]

### Placing Snow

Snow can be dropped in and tailored to a level by editing its properties — brightness, gravity, the size and count of flakes, how much snow and frost settle on surfaces, and more.

**To add snow to your level**

1. In the **Rollup Bar**, click **Entity**.

1. Under **Browser**, expand **Environment**.

1. Drag the **Snow** entity into your scene.

### Configuring Snow

The snow's settings are adjusted under **Entity Params** and **Entity Properties**.

**Snow Entity Properties**

| Properties | Description |
| --- | --- |
| Enabled | Enables snow effect |
| Radius | Sets the area on which snow falls |
| SnowFall |  |
| Brightness | Sets the brightness of the snow effect |
| GravityScale | Sets the gravity strength, which determines the rate at which snow falls |
| SnowFlakeCount | Sets the quantity of snowflakes |
| SnowFlakeSize | Sets size of individual snowflakes |
| TurbulenceFreq | Sets the frequency of the turbulence affecting the snow |
| TurbulenceStrength | Sets the strength of the turbulence affecting the snow |
| WindScale | Determines the impact of wind on the falling snow |
| Surface |  |
| FrostAmount | Sets the amount of frost on a surface |
| SnowAmount | Sets the amount of snow on a surface |
| SurfaceFreezing | Sets the degree to which surfaces appear frozen |

### Using Console Variables for Snow

The [console variables](console-intro.md) listed below apply to the snow entity.

**Snow Entity Console Variables**

| Variable | Description |
| --- | --- |
| r_Snow | Enables snow rendering |
| r_SnowDisplacement | Enables displacement for snow accumulation |
| r_SnowFlakeClusters | Number of snow flake clusters |
| r_SnowHalfRes | When enabled, renders snow at half resolution to conserve fill rate |

### Using the Snow Sample

Pairing the Snow and Clouds gems, the Snow Sample demonstrates using the Snow entity as an environmental special effect in a level. Its Snow entity illustrates how the snow falls and exposes properties you can adjust to vary that snowfall at random over time, making for a livelier, more dynamic weather feel.

![[Image NOT FOUND]]

## Render to Texture

### Render to Texture

****

| --- |
| This feature is in [preview] release and is subject to change. |

Turn on the Render to Texture gem so your game can make use of the **[Render to Texture](component-render-to-texture.md)** component. With that component you render the scene into a texture from a chosen camera's viewport — handy for game objects like mirrors and security-camera monitors, or for drawing 3D models.

![[Render to Texture gem in the Project Configurator.]]

**Note**
For now, the **Render to Texture** component works with DirectX 11 on Windows only.

## Building DirectX 12 Supported Applications

### Building DirectX 12 Supported Applications

Lumberyard ships a preview of DirectX 12, giving you the scaffolding to build DirectX 12 supported applications and to develop new features. For application development, DirectX 12 brings these advantages:
+ A modest bump in overall GPU performance on NVIDIA cards.
+ A small frame-rate gain in scenes that are bound by the GPU.
+ Supported features from DirectX 12 and DirectX 11.3 that include the following:
  + Rasterizer-ordered view with order independent transparency.
  + Tiled resources that allow you to develop textures virtually that you can then use on terrain.
  + Optimized texture streaming.
  + Conservative rasterization helps you develop and optimize ray tracing or voxel rendering, which you can use to develop certain rendering techniques such as global illumination (GI).

Performance can swing either way between DirectX 11 and DirectX 12 depending on the scene. Turning on DirectX 12, for instance, might cost you a little performance on CPU-bound scenes. Scenes heavy with draw calls can likewise slow down, depending on how big the scene is and how far the view reaches.

**To enable DirectX 12 rendering in Lumberyard**

1. On Windows 10, install the latest [Windows 10 SDK].
**Note**
Make a note of the Windows 10 SDK version. Windows lists this value under **Programs and Features**.

1. Open `system_windows_pc.cfg` in a text editor and append this parameter:

```
   r_Driver = DX12
   ```

1. Set up your Lumberyard project using one of these approaches:
   + Open `user_settings.options` in a text editor — it lives in the `lumberyard_version\dev\_WAF_` directory — and edit the parameters below, stripping any leading semicolons so the lines are uncommented:
     + In the `[Build Options]` section, set `win_build_renderer` to **DX12**.
     + In the `[Windows Options]` section, set `win_vs2017_winkit` to whichever Windows 10 SDK version you have (for example, **10.1.17134.12**).

Go to the `lumberyard_version\dev` directory, then in a command line window type the following:

```
     lmbr_waf configure
     ```
   + Alternatively, from a command line window, change to the `lumberyard_version\dev` directory and type:

```
     lmbr_waf configure --win-build-renderer=DX12 --win-vs2017-winkit=10.1.17134.12
     ```

1. From a command line window, compile your project with this command:

```
   lmbr_waf build_win_x64_vs2017_profile -p game_and_engine
   ```

1. Launch your game from the launcher. Confirmation that DX12 is active shows up in the top-right corner of the viewport.
![You can find the DirectX 12 setting in information level on the top-right of the game.]
**Note**
Should the DirectX version be missing from the viewport, confirm that the `r_DisplayInfo` console variable holds `1` or `2`. See [Using the Console Window](console-intro.md) for details.
For now, DirectX 12 isn't supported by Lumberyard Editor. Opening the game inside the editor falls back to DirectX 11.

To dig deeper into DirectX 12, consult [Taking Advantage of DirectX 11.2 Tiled Resources] and [Don't Be Conservative with Conservative Rasterization].

## Generating Stars \.dat File

### Generating Stars .dat File

Inside the Stars `.dat` file is the star data that drives sky rendering. Read this topic if you intend to alter that data; it presumes you're already comfortable producing binary files.

The star data sits at `Build\Engine\EngineAssets\Sky\stars.dat`. It gets loaded by the `CStars::LoadData` function, which is implemented in `CRESky.cpp`.

### File Format

A straightforward binary layout backs the Stars `.dat` file, so any editing tool can change it without much trouble. A header opens the file, and per-star entries follow it. The count of those entries is recorded in the header.

All types stored in little-endian format, float32 in IEEE-754 format.

The star data bundled in the SDK comes from real-world observations. As an alternative, you can lean on existing star catalogs to fill in this data for you.

These are the file's elements:

**Header (12 bytes)**

| Name | Offset | Type | Value |
| --- | --- | --- | --- |
| Tag | 0 | uint32 | 0x52415453 (ASCII: STAR) |
| Version | 4 | uint32 | 0x00010001 |
| NumStars | 8 | uint32 | Number of star entries in the file |

**Entry (12 bytes)**

| Name | Offset | Type | Value |
| --- | --- | --- | --- |
| RightAscension | 0 | float32 | in radians |
| Declination | 4 | float32 | in radians |
| Red | 8 | uint8 | star color, red channel |
| Green | 9 | uint8 | star color, green channel |
| Blue | 10 | uint8 | star color, blue channel |
| Magnitude | 11 | uint8 | brightness, normalized range |

## Toon Shading \(Experimental Feature\)

### Toon Shading (Experimental Feature)

Toon shading lets you fake cartoon-style visuals for your game. Rather than blend across a shade gradient, it relies on fewer shading colors so 3D graphics read as flat — perfect for giving your game a comic-book or cartoon feel. Behind the scenes, Lumberyard's toon shading maps the scene's luminance into a lookup table, and that table governs how smoothly the surface is shaded to land the look you're after.

A good practice with toon shading is to keep your game art's textures clean and sparse on patterns. In the same spirit, give your models a reduced feature count and a lower level of detail (LOD). Skip that and your models risk turning into dark meshes in the distance because of their feature lines. Dense vegetation polygons, for example, can come out looking too dark or riddled with black lines.

To switch toon shading on, set the console variable (CVAR) `r_AlphaBlendLayerCount` from the console.

Valid values: 0 – 1

For more information, see [Configuring Console Variables](console-intro.md#configuring-console-variables-cvars).

In the example level below, toon shading is off (`r_AlphaBlendLayerCount=0`).

![Image NOT FOUND]

In the example level below, toon shading is on (`r_AlphaBlendLayerCount=1`).

![Image NOT FOUND]

A few more examples with toon shading switched on:

![Image NOT FOUND]

![Image NOT FOUND]

## Understanding Water Properties

### Understanding Water Properties

Two sources combine to give water properties their color and overall look:
+ The reflections playing across the surface.
+ The way light meets the water molecules and the particles floating in the water. Lumberyard refers to this as *underwater fog*.

In the images that follow, notice how the bright highlights trace back to the sky reflection, showing up mostly at steep angles or at strong reflection points. Notice too how the underwater fog shifts in appearance, since particles like algae, dust, and plankton can reshape how the water reads.

**Example**
Here the underwater fog takes on a greenish cast.

![[Example ocean where the underwater fog appears green.]]

**Example**
Here the underwater fog takes on a brown cast.

![[Example ocean where the underwater fog appears brown.]]
Don't rely on reflection alone to get the look you're after. The water's look adds up from the surface reflection plus the underwater fog sitting below it.
