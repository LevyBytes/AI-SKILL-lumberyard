# Visual Components, Using Texture Atlases, Modifying A Ui Slice And Pushing Changes, Implementing New Fonts ...

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Visual Components; Using Texture Atlases; Modifying a UI Slice and Pushing Changes; Implementing New Fonts; Vegetation Debugging; Vegetation Parameters; Configuring Required Console Variables; Debugging your Virtual Reality Project; Using EBus Request Bus Interface for Virtual Reality.

## Visual Components

### Visual Components

An element accepts a single visual component, which is one of **Image**, **Particle Emitter**, or **Text**.

**Topics**
+ [Image](ui-editor-components-image.md)
+ [Particle Emitter](ui-editor-components-visual-particle-emitter.md)
+ [Text](ui-editor-components-text.md)

## Using Texture Atlases

### Using Texture Atlases

You can cut down draw calls by collecting individual textures into a texture atlas, then attaching one or more atlases to a UI canvas.

### Characteristics

UI canvases and texture atlases behave as follows:
+ Every UI canvas keeps its own list of texture atlases to load.
+ Atlases load alongside the UI canvas and unload when it does.
+ Should several UI canvases reference the same atlas, that atlas loads a single time.
+ When rendering textures, UI elements favor textures drawn from a loaded atlas whenever one is available.
+ An atlas stays loaded until every UI canvas that pulled it in has unloaded.

### Advantages

The chief benefits of texture atlases are:
+ A sizable drop in draw calls.
+ Better compression. Source textures whose dimensions aren't multiples of four go uncompressed, yet atlases are always compressed.
+ Guaranteed preloading of texture groups. Loading the canvas also loads its atlases.

For sample texture atlases, load the **UITextureAtlasSample** level in the Lumberyard SamplesProject.

**Topics**
+ [Characteristics](#ui-editor-texture-atlases-characteristics)
+ [Advantages](#ui-editor-texture-atlases-advantages)
+ [Creating a Texture Atlas](ui-editor-texture-atlases-creating.md)
+ [Adding Texture Atlases to a UI Canvas](ui-editor-texture-atlases-adding-texture-atlases-to-a-ui-canvas.md)
+ [Using Texture Atlases to Reduce UI Draw Calls](ui-editor-texture-atlases-using-texture-atlases-to-reduce-ui-draw-calls.md)

## Modifying a UI Slice and Pushing Changes

### Modifying a UI Slice and Pushing Changes

Within the **UI Editor**, editing UI slices and pushing changes works much as it does in the main Lumberyard Editor. For more on pushing changes through Lumberyard's component entity system, see [Working with Slices](component-slices.md).

These conventions hold when working with slices in the **UI Editor**:
+ Select an entity belonging to a slice instance and the **Properties** pane highlights in orange whichever properties differ between that entity and the slice it came from.
+ A UI slice may reference only entities inside itself—never any entity outside the slice.

Within the **Hierarchy** pane, elements that belong to a slice show up blue. Bold blue marks an element as the slice's root. Inside that root, an italic element marks a child slice.

**Example**
+ The element **Background** sits outside any slice.
+ **FontRenderingButton** is a root element whose child element **Text** lives within `submenubutton.slice`.

You can rename an instantiated slice locally, which masks the name of the slice it came from.

**To determine the slice that the element instantiated from**
+ Hover over the element. A tooltip surfaces the slice name and its path.

**To push local changes to the slice**

1. Right-click within the **Properties** pane, or on selected UI elements in the **Hierarchy** pane.

1. From the context menu, pick **Push to Slice**.

## Implementing New Fonts

### Implementing New Fonts

To bring fonts into your Lumberyard game UI, save the font asset into your game project and author an `.xml` file holding that font's specifics—the path to the font file and parameters shaping how it looks. Several font assets can be merged into one font family, and you can refine text appearance further with [Text Markup](ui-editor-components-text.md#ui-editor-component-text-styling-markup).

The procedures in this section let you:
+ [Add new fonts to your game UI](ui-fonts-adding-fonts.md)
+ [Create font families](ui-fonts-create-font-families.md)
+ [Configure font rendering quality](ui-fonts-rendering.md)

## Vegetation Debugging

### Vegetation Debugging

A collision can snap branches and tree trunks.

**e_vegetation 1 | 0**
Turns vegetation rendering on or off. 1 = on, 0 = off.

**e_MergedMeshesDebug 1**
Shows statistics covering the total memory that vegetation objects in the level consume.

**e_MergedMeshesDebug 2**
Renders the vegetation inside the cells that make up the merged meshes, color-coded by distance. Only the cells around the player should appear red—the cell the player occupies plus its eight neighbors—while every cell past that should be green.
Each cell is labeled above with its current LOD step and the cell's memory consumption, which refreshes as you move nearer or farther.

## Vegetation Parameters

### Vegetation Parameters

****

| --- |
| This topic references tools and features that are [legacy]. If you want to use legacy tools in Lumberyard Editor, disable the [CryEntity Removal gem] using the [Project Configurator] or the [command line]. To learn more about legacy features, see the [Lumberyard Legacy Reference]. |

For a vegetation object you've already selected, the parameters below live in the **Terrain**, **Vegetation** panel of the **Rollup Bar**. They can be adjusted across one or several selected objects at once.

Except where stated otherwise, these parameters affect only vegetation assets that are newly added and placed.

**Size**
Resizes vegetation objects as they're placed. Use it to scale the vegetation uniformly, with 1 standing for 100%.

**SizeVar**
Caps how much the size may vary across a batch of newly placed objects of one kind. Leave Size at 1 and set SizeVar to 0.2 for a pleasant spread of sizes.

**RandomRotation**
Spins objects at random as you paint new vegetation. Setting up a RandomRotation on the objects when you paint them yields a more natural look and spread. The feature operates only with the Paint Object tool.

**AlignToTerrainCoefficient**
Tips the vegetation object away from the ground. With it applied, vegetation on cliffs leans off the surface rather than shooting straight up.

**UseTerrainColor**
Lets each object pick up the underlying terrain's color for a tighter match. Use it to blend grass into the terrain color beneath it. It works on other objects too, but grass benefits most, and it's especially handy for making grass seem to fade off into the distance.

**AllowIndoor**
Lets the vegetation render inside vis areas.

**Bending**
Drives how much the vegetation objects deform from bending. The range runs 0 to 100, where 0 is no bending and 100 is the maximum, scaled by the level's environment wind (WindVector).

**GrowOnBrushes**
Governs whether objects are placed on brushes.

**GrowOnTerrain**
Governs whether objects are placed on terrain. Handy when you want placement on brushes only.

**AutoMerged**
Switches on the AutoMerged system for this object. For more information, see [Using AutoMerged Wind Bending Effects](vegetation-bending-automerged-intro.md).

**Stiffness**
Drives the stiffness of the selected vegetation and how strongly it responds to physics for AutoMerged vegetation.

**Damping**
Drives how strongly AutoMerged vegetation responds to physics damping.

**AirResistance**
How strongly vegetation pushes back against air movement (wind). Comparable to the Bending setting but built specifically for AutoMerged vegetation.

**Pickable**
Lets the player pick the object up.

**Density**
Controls the spacing between individual objects you create while painting new vegetation, on a scale of 0 to 100. If the density exceeds your brush radius the vegetation won't be created, so always keep a workable brush radius.

**ElevationMin**
Caps the lowest height at which vegetation objects can be painted. For underwater vegetation, set it below the ocean; 0 is a safe pick.

**ElevationMax**
Caps the highest height at which vegetation objects can be painted.

**SlopeMin**
Caps the shallowest terrain angle on which vegetation objects can be painted, where 255 equals 90 degrees. Once SlopeMin is above 0, flat ground no longer accepts objects.

**SlopeMax**
Caps the steepest terrain angle on which vegetation objects can be painted, where 255 equals 90 degrees. Once SlopeMax drops below 255, very steep areas no longer accept objects.

**CastShadow**
Makes the object throw a shadow tied to the minimum chosen **Config Spec** setting. High, for instance, won't apply on Low or Medium specs.

## Configuring Required Console Variables

### Configuring Required Console Variables

Console variables – Console variables (CVARs) are a kind of variable you can tweak through Lumberyard's console interface. For more information, see [Using the Console Window](console-intro.md).

The console variable below has to be set so your project can support the head-mounted display.

**output_to_hmd = 1**
Turns on output to the head-mounted display (HMD) and lets users toggle stereoscopic output mid-game. With it on, the connected headset's height and width resolution are detected and applied automatically.

Set the console variables below to 0 to switch them off. These features are either pointless for virtual reality or too heavy for a virtual reality environment.

**r_DepthOfField = 0**
Turns off the depth of field setting. 0 = disabled; 1 = enabled; 2 = hdr time of day enabled.

**r_MotionBlur = 0**
Turns off the motion blur setting. 0 = no motion blur; 1 = camera and object motion blur; 2 = debug mode.

**r_ResolutionScale**
A float value. Scales the resolution to gain performance. For instance, **0.5** halves the resolution in both width and height while keeping the aspect ratio.

**e_gi = 0**
Turns off the global illumination setting. 0 = disabled; 1 = enabled.

### Optional Console Variables

The console variables below are optional yet strongly advised. Switching off the rendering features that follow yields better performance in a virtual reality environment. Should you need any rendering feature that these example variables explicitly disable, you can re-enable it, though performance will suffer.

**sys_spec = 2**
Sets the system configuration spec to medium. 0 = custom; 1 = low; 2 = medium; 3 = high; 4 = very high.

**r_ssdoHalfRes = 3**
Applies [screen space directional occlusion (SSDO)](ly-glos-chap.md#ssdo) bandwidth optimizations to half-resolution output. 0 = full resolution; 1 = lower resolution; 2 = low res depth (except for small camera field of views) to avoid artifacts; 3 = half resolution output.

**r_Refraction = 0**
Turns off refraction. 0 = disabled; 1 = enabled.

**r_CBufferUseNativeDepth = 0**
Stops the depth buffer from being used as the coverage buffer. 0 = disabled; 1 = enabled.

**r_DeferredShadingTiled = 0**
Turns off tiled shading. 0 = disabled; 1 = tiled forward shading for transparent objects; 2 = tiled deferred and forward shading; 3 = tiled deferred and forward shading with debug info; 4 = light coverage visualization.

**r_SSReflections = 0**
Turns off glossy screen space reflections. 0 = disabled; 1 = enabled.

### Known Issue

The VR system has a known issue: leaving the console variable `e_CheckOcclusion` set to `1` (its default) can make the Entity geometry flicker now and then.

The `e_CheckOcclusion` console variable runs a visible check inside the check occlusion job.

To head off the flicker, the VR sample levels now ship with `e_CheckOcclusion = 0`, and we suggest setting this console variable to `0` in your other projects too.

## Debugging your Virtual Reality Project

### Debugging your Virtual Reality Project

Debugging your virtual reality project can happen either from a running game instance or from within Lumberyard Editor. The head-mounted displays Lumberyard supports emit debugging information once debugging is switched on.

**To enable debugging**
+ Switch on one or both of the following [console variable](virtual-reality-cvars.md)s:
  + Set **hmd_debug_info** to **1** (enabled) – Shows debug information supplied by the associated HMD SDK.
  + Set **hmd_debug_camera** to **1** (enabled) – Tries out an editor-style debug camera at runtime. With it on, players steer the camera with the WASD keys relative to where the camera faces, the HMD included. In ordinary (non-VR) mode, hold the right mouse button to swing the camera's rotation.

While in debug mode, motion controllers show up as white crosshairs. So if you've assigned an object or entity to stand in for the motion controller in the gameplay world, it renders with white crosshairs. The picture below shows two controllers—one with render geometry assigned, the other without.

![[Image NOT FOUND]]

## Using EBus Request Bus Interface for Virtual Reality

### Using EBus Request Bus Interface for Virtual Reality

To talk to other components in your game, call the request function below over the StereoRendererBus event bus (EBus) interface.

For more information about using the EBus interface, see [Working with the Event Bus (EBus) system](ebus-intro.md).

### IsRenderingToHMD

Returns true when the renderer is drawing to the HMD.

**Parameters**
None

**Response**
`True` or `False`

**Scriptable**
Yes
