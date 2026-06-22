# Vegetation Shader, Watervolume Shader, Creating Static Skyboxes, Adding Waterfalls ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Vegetation Shader; WaterVolume Shader; Creating Static Skyboxes; Adding Waterfalls; Animating the UI; Scripted Tweener Entity System; Tweener Supported Components; Tweener Lua Script; Tweener Parameters; Tweener Sample Level; Tweener Timeline.

## Vegetation Shader

### Vegetation Shader

Use the Vegetation shader to draw trees, bushes, grass, and similar foliage, and to drive assorted bending-motion effects on them.

For the best look and performance from this shader, follow these guidelines:
+ Set **AlphaTest** to `50` for opacity.
+ Set the **Diffuse** color to `128,128,128` for lighting.

### Shader Parameters

**Bending branch amplitude**
Drives the motion of the blue color within the complex bending setup.
Default value: `-0.5`

**Bending edges amplitude**
Drives the motion of the red color within the complex bending setup.
Default value: `0.2`

**Blend Factor**
Adjusts how visible the blending layer is. You must first enable the **Blendlayer** generation parameter.
Default value: `0`

**Blend Falloff**
Adjusts the blend falloff.
Default value: `1`

**Blend Layer 2 Spec**
Adjusts the specular intensity of the second blend layer. You must first enable the **Blendlayer** generation parameter.
Default value:

**Blend Layer 2 Tiling**
Adjusts the tiling of the second blend layer. You must first enable the **Blendlayer** generation parameter.
Default value:

**Blend Mask Tiling**
Adjusts the tiling of the blend mask.
Default value: `1`

**Cap opacity fall off**
Manages how alpha test textures fade when viewed at a sharp angle (so they read less like a flat plane). At `1` it's off; at `0` it's fully on.
Default value: `1`

**Detail bending frequency**
Sets the bending speed for the complex (wind) bending. Keep this value properly proportioned to the wind in your level.
Default value: `1`

**Indirect bounce color**
Sets how much color is bounced indirectly.
Default value: `136`, `136`, `136`

**Terrain Color Blend**
Governs how much terrain color mixes into the diffuse color up close. **Use Terrain Color** must be enabled for the chosen vegetation object first, unless **AutoMerge** is on.
Default value: `0`

**Terrain Color Blend Dist**
Governs how much terrain color mixes into the diffuse color at distance. **Use Terrain Color** must be enabled for the chosen vegetation object first, unless **AutoMerge** is on.
Default value: `0.5`

**Transmittance Color**
Tints the translucency. You must first enable the **Leaves** or **Grass** shader generation parameter.
Default value: `255`, `255`, `203`

### Shader Generation Parameters

**Leaves**
Turns on leaf shading and leaf animation. Because this drives Lumberyard into much more complex and costly shading, switch it on only when rendering leaves.

**Grass**
Turns on cheap, simple grass rendering. Specular and normal map settings are effectively off, leaving only diffuse shading.

**Detail bending**
Turns on detail bending to simulate wind across vegetation objects. Use it only for leaves and grass, and remember to paint the required vertex colors.

**Detail mapping**
Turns on detail mapping.

**Blendlayer**
Turns on a normal-mapped diffuse layer blended over the base material.

**Displacement mapping**
Turns on displacement mapping. Needs a height map (_displ format).

**Phong tessellation**
Turns on a rough approximation of smooth surface subdivision.

**PN triangles tessellation**
Turns on a rough approximation of smooth surface subdivision.

## WaterVolume Shader

### WaterVolume Shader

The Watervolume shader renders volumetric bodies of water — lakes, pools, rivers — and supplies assorted reflection, ripple, and foam effects. For the ocean, switch to the [Water Shader](shader-ref-water.md) instead. Keep these usage notes in mind for this shader:
+ The Detail normals texture isn't supplied externally — Lumberyard generates it in code.
+ Until you drop a texture into the **Decal** slot, the **Decal** parameters stay hidden under **Shader Params**. The **Decal Bumpmap** slot likewise shows up once you do this.
+ Put flow map textures in the **Detail** slot.

### Shader Parameters

**Detail normals scale**
Scales how intense the detail bump normals are.
Default value: 0.5

**Detail tiling**
Controls the detail bump tiling.
Default value: 2.5

**Env projection scale**
Controls the projection scale — that is, the tiling — of the chosen environment map.
Default value: 20

**Env reflection amount**
Controls the environment map's reflection amount, which Specular Color can offset.
Default value: 1

**Flow map scale**
Controls the flow map texture's scale, meaning its tiling. Enable **Water flow map** under **Shader Generations Params** to access this property.
Default value: 0

**Flow speed**
Sets how fast the flow effect moves. You must first enable the **Water flow** shader generation parameter.
Default value: 0

**Foam amount**
Controls how much foam sits on the water surface. You must first enable the **Foam** shader generation parameter.
Default value: 1

**Foam soft intersection**
Controls how foam reacts to contact areas. Foam gathers around intersecting objects and the terrain once it nears the surface. You must first enable the **Foam** shader generation parameter.
Default value: 0.75

**Foam tiling**
Sets how much the foam texture tiles. You must first enable the **Foam** shader generation parameter.
Default value: 12

**Normals scale**
Controls the normals scale. Don't mix this parameter up with Detail normals.
Default value: 1.25

**Rain ripples tiling**
Sets how much the rain ripples texture tiles.
Default value: 1

**Realtime reflection amount**
Governs how much the Realtime Reflection reflects.
Default value: 1

**Soft intersection factor**
Behaves like Foam soft intersection but applies to the base water surface.
Default value: 1

**Tiling**
Adjusts how much the texture map tiles over the water surface.
Default value: 10

**Vertex wave scale**
Sets the strength of the vertex-displaced wave animation.
Default value: 0.125

### Shader Generation Parameters

**Realtime Reflection**
Turns on approximate real-time reflections.

**Water flow**
Turns on water flowing along geometry UVs.

**Water flow map**
Turns on water flow driven by a flow map.

**Water flow map strength**
Turns on extra water-flow strength controls, which rely on the blue channel for strength.

**Sun specular**
Turns on water sunshine.

**Debug flow map**
Turns on flow map visualization.

**Foam**
Turns on foam.

## Creating Static Skyboxes

### Creating Static Skyboxes

Static skies rely on the [Sky Shader](shader-ref-sky.md) together with a skybox — a cube textured on five faces (the bottom is left out) — letting you fake the sky across your level. Static skies can't take advantage of dynamic or animated **Time of Day** effects, HDR settings, or sun and moon parameters.

To make a static sky, build a skybox material and then apply that material to the skybox.

**Topics**
+ [Creating Skybox Materials](sky-skyboxes-materials-creating.md)
+ [Applying Skybox Materials to a Skybox](sky-skyboxes-materials-applying.md)
+ [Changing Skybox Parameters](sky-skyboxes-params.md)
+ [Switching Skyboxes with the Script Canvas Editor](sky-skyboxes-switch.md)

## Adding Waterfalls

### Adding Waterfalls

A waterfall makes a natural addition to cliffs, or to spots where a river drops in elevation or shifts course. You place waterfalls as 2D decals in the terrain.

**To add a waterfall**

1. From Lumberyard Editor, pick **Tools**, **Material Editor**.

1. In the Material Editor, pick a fitting texture asset.

1. Beneath **Material Settings**, pick the **Waterfall** shader.

1. Beneath **Texture Maps**, set the texture into the alpha channel of the **Diffuse** texture map.

1. Open **Diffuse\Oscillator** and tune the parameter values to give the texture a believable animated effect.

1. Beneath **Shader Params**, tune the **Foam** parameters as needed.

1. Tune the remaining material settings and shader parameters as needed.

1. Set the waterfall into your level, clicking to build a simple geometry that hugs the terrain.

1. Add water (rain) particle effects if you'd like.

## Animating the UI

### Animating the UI

To animate your game's UI, you can reach for either of these tools:

[**Scripted Entity Tweener System**](ui-animating-tweener.md)
Delivered as a gem, this system relies on custom Lua scripts to produce powerful, flexible animations.

[**UI Animation Editor**](ui-animation.md)
A GUI embedded within the **UI Editor**, this tool can build complex animations. You trigger your animation sequences with Script Canvas, through the UiAnimationBus eBus, or via C++ scripting.

## Scripted Tweener Entity System

### Scripted Tweener Entity System

For building powerful, flexible animations through scripts, Lumberyard offers the Scripted Tweener Entity system. Using it means you first [enable](gems-system-using-project-configurator.md) the [Scripted Tweener Entity](gems-system-gem-scripted-tweener.md) gem. Within the [Samples Project](sample-project-samples.md), that gem comes enabled out of the box.

While the Scripted Tweener Entity system mostly animates entities in the **UI Editor**, it also handles the Lumberyard component entities below.
+ [Particle](component-particle.md)
+ Lights – [Point Light](component-point-light.md), [Area Light](component-area-light.md), and [Projector Light](component-projector-light.md).
+ [Mesh](component-static-mesh.md)
+ [Transform](component-transform.md)

For the full list, see [Tweener Supported Components](ui-animating-tweener-components.md).

**Topics**
+ [Understanding Tweeners](ui-animating-tweener-understanding.md)
+ [Tweener Sample Level](ui-animating-tweener-sample.md)
+ [Tweener Supported Components](ui-animating-tweener-components.md)
+ [Tweener Lua Script](ui-animating-tweener-lua-code.md)
+ [Tweener Parameters](ui-animating-tweener-parameters.md)
+ [Tweener Timeline](ui-animating-tweener-timeline.md)

## Tweener Supported Components

### Tweener Supported Components

Any entity parameter that the tweener system currently recognizes can be driven through the Scripted Entity Tweener system.

The roster of supported entity parameters lives in the `lumberyard_version\dev\Gems\ScriptedEntityTweener\Assets\Scripts\ScriptedEntityTweener\ScriptedEntityTweener.lua` file, within the `self.animationParameterShortcuts` table.

Below, the `self.animationParameterShortcuts` table taken from inside `ScriptedEntityTweener.lua` is shown.

```
		self.animationParameterShortcuts =
		{
			--UI Related
			["opacity"] = {"UiFaderComponent", "Fade" },
			["imgColor"] = {"UiImageComponent", "Color" },
			["layoutMinWidth"] = {"UiLayoutCellComponent", "MinWidth" },
			["layoutMinHeight"] = {"UiLayoutCellComponent", "MinHeight" },
			["layoutTargetWidth"] = {"UiLayoutCellComponent", "TargetWidth" },
			["layoutTargetHeight"] = {"UiLayoutCellComponent", "TargetHeight" },
			["layoutExtraWidthRatio"] = {"UiLayoutCellComponent", "ExtraWidthRatio" },
			["layoutExtraHeightRatio"] = {"UiLayoutCellComponent", "ExtraHeightRatio" },
			["layoutColumnPadding"] = {"UiLayoutColumnComponent", "Padding" },
			["layoutColumnSpacing"] = {"UiLayoutColumnComponent", "Spacing" },
			["layoutRowPadding"] = {"UiLayoutRowComponent", "Padding" },
			["layoutRowSpacing"] = {"UiLayoutRowComponent", "Spacing" },
			["scrollHandleSize"] = {"UiScrollBarComponent", "HandleSize" },
			["scrollHandleMinPixelSize"] = {"UiScrollBarComponent", "MinHandlePixelSize" },
			["scrollValue"] = {"UiScrollBarComponent", "Value" },
			["sliderValue"] = {"UiSliderComponent", "Value" },
			["sliderMinValue"] = {"UiSliderComponent", "MinValue" },
			["sliderMaxValue"] = {"UiSliderComponent", "MaxValue" },
			["sliderStepValue"] = {"UiSliderComponent", "StepValue" },
			["textSize"] = {"UiTextComponent", "FontSize" },
			["textColor"] = {"UiTextComponent", "Color" },
			["textCharacterSpace"] = {"UiTextComponent", "CharacterSpacing" },
			["textSpacing"] = {"UiTextComponent", "LineSpacing" },
			["textInputSelectionColor"] = {"UiTextInputComponent", "TextSelectionColor" },
			["textInputCursorColor"] = {"UiTextInputComponent", "TextCursorColor" },
			["textInputCursorBlinkInterval"] = {"UiTextInputComponent", "CursorBlinkInterval" },
			["textInputMaxStringLength"] = {"UiTextInputComponent", "MaxStringLength" },
			["tooltipDelayTime"] = {"UiTooltipDisplayComponent", "DelayTime" },
			["tooltipDisplayTime"] = {"UiTooltipDisplayComponent", "DisplayTime" },
			["scaleX"] = {"UiTransform2dComponent", "ScaleX" },
			["scaleY"] = {"UiTransform2dComponent", "ScaleY" },
			["pivotX"] = {"UiTransform2dComponent", "PivotX" },
			["pivotY"] = {"UiTransform2dComponent", "PivotY" },
			["x"] = {"UiTransform2dComponent", "LocalPositionX" },
			["y"] = {"UiTransform2dComponent", "LocalPositionY" },
			["rotation"] = {"UiTransform2dComponent", "Rotation" },
			["w"] = {"UiTransform2dComponent", "LocalWidth" },
			["h"] = {"UiTransform2dComponent", "LocalHeight" },

--3d transform
			["3dposition"] = {"TransformComponent", "Position" },
			["3drotation"] = {"TransformComponent", "Rotation" },
			["3dscale"] = {"TransformComponent", "Scale" },
			--Camera
			["camFov"] = {"CameraComponent", "FieldOfView" },
			["camNear"] = {"CameraComponent", "NearClipDistance" },
			["camFar"] = {"CameraComponent", "FarClipDistance" },
			--[[
			--Some available virtual properties without shortcuts
			--Lights
			[""] = {"LightComponent", "Visible" },
			[""] = {"LightComponent", "Color" },
			[""] = {"LightComponent", "DiffuseMultiplier" },
			[""] = {"LightComponent", "SpecularMultiplier" },
			[""] = {"LightComponent", "Ambient" },
			[""] = {"LightComponent", "PointMaxDistance" },
			[""] = {"LightComponent", "PointAttenuationBulbSize" },
			[""] = {"LightComponent", "AreaMaxDistance" },
			[""] = {"LightComponent", "AreaWidth" },
			[""] = {"LightComponent", "AreaHeight" },
			[""] = {"LightComponent", "AreaFOV" },
			[""] = {"LightComponent", "ProjectorMaxDistance" },
			[""] = {"LightComponent", "ProjectorAttenuationBulbSize" },
			[""] = {"LightComponent", "ProjectorFOV" },
			[""] = {"LightComponent", "ProjectorNearPlane" },
			[""] = {"LightComponent", "ProbeAreaDimensions" },
			[""] = {"LightComponent", "ProbeSortPriority" },
			[""] = {"LightComponent", "ProbeBoxProjected" },
			[""] = {"LightComponent", "ProbeBoxHeight" },
			[""] = {"LightComponent", "ProbeBoxLength" },
			[""] = {"LightComponent", "ProbeBoxWidth" },
			[""] = {"LightComponent", "ProbeAttenuationFalloff" },
			--Particles
			[""] = {"ParticleComponent", "Visible" },
			[""] = {"ParticleComponent", "Enable" },
			[""] = {"ParticleComponent", "ColorTint" },
			[""] = {"ParticleComponent", "CountScale" },
			[""] = {"ParticleComponent", "TimeScale" },
			[""] = {"ParticleComponent", "SpeedScale" },
			[""] = {"ParticleComponent", "GlobalSizeScale" },
			[""] = {"ParticleComponent", "ParticleSizeScaleX" },
			[""] = {"ParticleComponent", "ParticleSizeScaleY" },
			--Static mesh
			["meshVisibility"] = {"StaticMeshComponent", "Visibility" },
		...
```

## Tweener Lua Script

### Tweener Lua Script

Playing an animation in the Scripted Entity Tweener system requires a baseline amount of code. As covered in [Tweener Sample Level](ui-animating-tweener-sample.md), that code goes into a Lua script. Copy and paste it into a text file, then switch the file extension to `.lua`. The script is then used inside a **Lua script** component. For background on Lua script components, see [Adding Lua Scripts to Component Entities](lua-scripting-intro-add-script-to-component.md).

The example that follows tweens the entity's opacity linearly to `0.5` across `5` seconds.

```
local AnimateUiEntity =
{
	Properties =
	{
		ToAnimate = {default = EntityId()},
	},
}
function AnimateUiEntity:OnActivate()
	self.tickBusHandler = TickBus.Connect(self)
	self.ScriptedEntityTweener = require("Scripts.ScriptedEntityTweener.ScriptedEntityTweener")
end

function AnimateUiEntity:OnTick(deltaTime, timePoint)
	self.tickBusHandler:Disconnect()
	self.ScriptedEntityTweener:StartAnimation
	{
		id = self.Properties.ToAnimate,
		duration = 5.0,
		["opacity"] = 0.5,
	}
end
function AnimateUiEntity:OnDeactivate()
	self.ScriptedEntityTweener:OnDeactivate()
end
return AnimateUiEntity
```

In the next example you see a complete call carrying every default parameter. Here the entity travels to the `["x"]` and `["y"]` positions named in the code over a `duration` of `5` seconds.

```
self.ScriptedEntityTweener:StartAnimation
	{
		id = self.Properties.ToAnimate,
		duration = 5.0,
		["x"] = 150, ["y"] = 200,
		timeIntoTween = 0, -- Start tween some seconds in
		easeMethod = ScriptedEntityTweenerEasingMethod_Linear,
		easeType = ScriptedEntityTweenerEasingType_In,
		delay = 0,
		timesToPlay = 1,
		isFrom = false,
		isPlayingBackward = false,
		uuid = Uuid.Create(),
		--onComplete = function() Debug.Log("Called when this animation is done") end
		--onUpdate = function(currentValue, currentProgressPercent) Debug.Log("Called when this animation updates") end
		--onLoop = function() Debug.Log("Looped animation”) end
	}
```

For descriptions of the parameters, see [Tweener Supported Components](ui-animating-tweener-components.md).

## Tweener Parameters

### Tweener Parameters

Scripted Entity Tweener parameters give you flexibility to tailor your tweener animations. Pair them with a [timeline](ui-animating-tweener-timeline.md) to unlock all sorts of possibilities.

Customize your animation with the tweener parameters below.

**duration**
Sets, in seconds, how long the animation takes to travel from its start value to its end value.

**["x"] and ["y"]**
Shortcuts to the `x` and `y` values on a `UiTransform2dComponent`, which every UI entity carries automatically. The complete shortcut list is in `lumberyard_version\dev\Gems\ScriptedEntityTweener\Assets\Scripts\ScriptedEntityTweener\ScriptedEntityTweener.lua`.

**timeIntoTween**
Makes a tween kick off at a chosen point, measured in seconds. As an example, with `duration` set to `6` and `timeIntoTween` set to `3`, the tween launches straight at its midpoint and wraps up three seconds later.

**easeMethod **
Sets which [easing type](ui-animating-tweener-understanding-types.md) the tween uses.
+ `ScriptedEntityTweenerEasingMethod_Linear`
+ `ScriptedEntityTweenerEasingMethod_Quad`
+ `ScriptedEntityTweenerEasingMethod_Cubic`
+ `ScriptedEntityTweenerEasingMethod_Quart`
+ `ScriptedEntityTweenerEasingMethod_Quint`
+ `ScriptedEntityTweenerEasingMethod_Sine`
+ `ScriptedEntityTweenerEasingMethod_Expo`
+ `ScriptedEntityTweenerEasingMethod_Circ`
+ `ScriptedEntityTweenerEasingMethod_Elastic`
+ `ScriptedEntityTweenerEasingMethod_Back`
+ `ScriptedEntityTweenerEasingMethod_Bounce`

**easeType**
Adjusts `easeMethod`.
+ `ScriptedEntityTweenerEasingType_In`
+ `ScriptedEntityTweenerEasingType_Out`
+ `ScriptedEntityTweenerEasingType_InOut`

**delay**
Sets how many seconds to wait before the animation begins.

**timesToPlay**
How many times the animation runs. Pass `-1` to loop it forever.

**isFrom**
When `false`, the animation begins at the value held in the component and finishes at the value given in the script.
When `true`, it begins at the script's value and finishes at the component's value.

**isPlayingBackward**
When `true`, the animation runs in reverse. Reverse playback requires that you set `timeIntoTween`; leave `timeIntoTween` unset and this parameter does nothing.

**uuid**
An ID the Scripted Entity Tweener system creates for debugging. There is no need for you to change or supply a value.

**onComplete, onUpdate, and onLoop**
Supply these parameters to register a callback that fires when the animation finishes, updates, or loops. `onUpdate` additionally hands back the animation's current completion percentage along with the animated parameter's current value.

## Tweener Sample Level

### Tweener Sample Level

For a working example level built around tweeners, turn to the [Samples Project](sample-project-samples.md).

**To see example Scripted Entity Tweeners in action**

1. From Lumberyard Editor, inside the [Samples Project](sample-project-samples.md), open the level `Samples\ScriptedEntityTweenerSample\SampleFullscreenAnimation`.
![[Example level that uses Scripted Entity Tweener.]]

1. Enter gameplay mode by pressing **Ctrl+G**. Tweeners drive the animation of the header, list items, earth, stars, and spaceship.
![[Animated demonstration of the Sample Level for Tweeners]]

1. Hit **Esc** to leave.

**To view the sample UI canvas**

1. Open the [**UI Editor**](ui-editor-using.md).

1. Choose **File**, **Open Canvas**.

1. Browse to the `lumberyard_version\dev\SamplesProject\UI\Canvases\ScriptedEntityTweenerSample` directory and pick `MenuAnimateInSample.uicanvas`.

**To view the sample Lua Script with the tweener code**

1. From the **Hierarchy** pane, select **MenuSample**.

1. Within the **Properties** pane, under the **Lua Script** component, beside **Script**, choose the **{ }** icon. The `samplescreenanimation` script then opens in the **Lua Editor**.
![[Select the Lua script for the sample tweener code.]]

1. Look at how the script puts the listed parameters to use. For the complete parameter list, see [Tweener Parameters](ui-animating-tweener-parameters.md).

Give these a try:
   + Adjust the [`easeMethod`](ui-animating-tweener-parameters.md#ui-animating-tweener-easemethod) parameter, particularly on the blocks containing `id = self.Properties.CharacterImage`, which stand for the spaceship.
   + Raise or lower the `duration` parameter.
   + Alter the starting position **["x"]** and **["y"]**.

1. Save what you changed and close the **Lua Editor**.

1. Back in the **UI Editor**, choose **Preview** at the top right to watch how your edits play out in the game UI.

## Tweener Timeline

### Tweener Timeline

The Scripted Entity Tweener system lets you build a timeline for fine-grained command over your animations. Animations can be chained and grouped, and you can pause, resume, seek, run them backward, label them, and even change their playback speed on the fly.

Building a timeline is a matter of adapting the Lua script below.

In this example, the script first grows the entity named by `ToAnimate`, taking it from its original size up to a width `["w"]` and height `["h"]` of `600`. It then shrinks that entity down to a width `["w"]` and height `["h"]` of `200`.

```
local AnimateUiEntity =
{
	Properties =
	{
		ToAnimate = {default = EntityId()},
	},
}

function AnimateUiEntity:OnActivate()
	self.tickBusHandler = TickBus.Connect(self)
	self.ScriptedEntityTweener = require("Scripts.ScriptedEntityTweener.ScriptedEntityTweener")
end

function AnimateUiEntity:OnTick(deltaTime, timePoint)
	self.tickBusHandler:Disconnect()
	self.timeline = self.ScriptedEntityTweener:TimelineCreate()
	self.timeline:Add(
		{
			id = self.Properties.ToAnimate,
			easeMethod = ScriptedEntityTweenerEasingMethod_Bounce,
			easeType = ScriptedEntityTweenerEasingType_In,
			duration = 3.0,
			["w"] = 600, ["h"] = 600,
		})
	self.timeline:Add(
		{
			id = self.Properties.ToAnimate,
			easeMethod = ScriptedEntityTweenerEasingMethod_Sine,
			easeType = ScriptedEntityTweenerEasingType_in-out,
			duration = 3.0,
			["w"] = 200, ["h"] = 200,
		})
	self.timeline:Play()
end

function AnimateUiEntity:OnDeactivate()
	self.ScriptedEntityTweener:OnDeactivate()
end

return AnimateUiEntity
```

The next example runs through every supported timeline operation.

```
-- Chained animations
self.timeline = self.ScriptedEntityTweener:TimelineCreate()
self.timeline:Add(…)
self.timeline:Add(…)
self.timeline:Play()

--Labels
self.timeline:AddLabel("Label", 0.5) –Add label that specifies 0.5 seconds  into animation
self.timeline:Play("Label") –Play from label

--General timeline operations
local animationParameters = { id = self.Properties.ToAnimate, duration = 3, ["opacity"] = 0.5 }
self.timeline:Add({animationParameters}, {["label"] = "LabelName"}, ["offset"] = 2) --Start animation 2 seconds after LabelName
self.timeline:Add({animationParameters}, {["initialStartTime"] = 2}, ["offset"] = -1) --Start animation at second 1

self.timeline:Play()
self.timeline:Play(2) –-Play timeline starting at 2 seconds
self.timeline:Pause() --Pause timeline
self.timeline:Resume() --Resumes timeline, Play() also resumes
self.timeline:Seek(3) --Play timeline starting at 3 seconds
self.timeline:PlayBackwards() --Start playing animation backwards
self.timeline:PlayBackwards(3) –-Start playing animation backwards starting from second 3
self.timeline:SetSpeed(2) –-Start playing animation at 2x speed
```
