# Fbx Soft Naming Conventions, Using The Lightingarc Sample, Chatplay Gem, Emotion Fx Animation Gem ...

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: FBX soft naming conventions; Using the LightingArc Sample; ChatPlay Gem; EMotion FX Animation Gem; Customizing a Lightning Arc Preset; LmbrCentral Gem; PhysX Characters; Scripted Entity Tweener Gem; Virtual Gamepad Gem.

## FBX soft naming conventions

### FBX soft naming conventions

When authoring assets in content tools like Autodesk 3ds Max or Maya, you can lean on soft naming conventions. These are prefixes or suffixes attached either to scene nodes or to the `.fbx` file name itself. Inside Lumberyard, **Asset Processor** spots each soft naming convention and carries out a matching action.

Lumberyard offers soft naming conventions to spare content creators the steps they'd otherwise perform by hand in **FBX Settings**. Based on whichever conventions you apply, **Asset Processor** wires the corresponding modifiers into the scene settings on its own.

**Contents**
+ [Viewing soft naming conventions](#viewing-the-fbx-soft-naming-convention)
+ [Soft naming convention parameters](#understanding-the-soft-naming-convention-parameters)
+ [Examples](#soft-naming-convention-examples)
+ [Configuring soft naming conventions](#configuring-soft-naming-conventions)
+ [Moving FBX files between projects](#moving-fbx-files-between-project)

**Note**
**FBX Settings** depends on the Scene Processing gem, which is turned on by default.

The conventions in use today, and the actions tied to each, appear in the table below.

**Default soft naming conventions**

| Soft Naming Convention | Method | Supported Modules | Example | Asset Processor Action |
| --- | --- | --- | --- | --- |
| _phys | Apply suffix to node name. | CryPhysics, PhysX | legMesh_phys | Nodes with the _phys suffix are treated as a physics proxy. A physics proxy modifier is automatically added. |
| `_lod1` `_lod2` `_lod3` `_lod4` `_lod5` | Apply suffix to node name. | Graphics | `jack_lod1` `jack_lod2` `jack_lod3` `jack_lod4` `jack_lod5` | Nodes are treated as LoD meshes. The scene settings automatically add an LoD modifier with each suffixed node. |
| _ignore | Apply suffix to node name. | Graphics and CryPhysics | jackSkeleton_ignore | Asset Processor ignores and doesn't process nodes with the _ignore suffix. |
| _anim | Apply suffix to file name. | CryAnimation | jackMoves_anim.fbx | For .fbx file names with the _anim suffix, Asset Processor processes only the animations in the .fbx file. |

### Viewing soft naming conventions

The System Entity Editor lets you inspect the soft naming conventions your project currently uses.

**To view the soft naming conventions**

1. Within **Project Configurator**, open **Advanced Editor Settings** for your project.

1. Open up the **Scene Processing Config** section, where the soft naming conventions live.
**Note**
Should the **Scene Processing Config** section be missing, click **Add Component**, then pick **Scene Processing Config**.
![Example System Entity Editor for default soft naming conventions.]

### Soft naming convention parameters

Through the System Entity Editor you can match files against whatever pattern you set for a node name or file name. Each soft naming convention is matched by the node-name or file-name pattern you provide.

Matching can be done three ways:

**Postfix**
Tests whether the node or file name ends with the given pattern. For file names, the extension is left out.

**Prefix**
Tests whether the node or file name begins with the given pattern. Any paths preceding the node or file name are ignored here.

**Regex**
When you need elaborate pattern matching, regular expressions can target a full node (say, `root.group_a.group_b.mesh`) or file path (say, `example/file/object.fbx`). It's the more involved route but pays off when you want fine-grained control — for instance, you could make every file under an `/animation/` directory export animation files only.

Under **Node name settings**, the choices available are:

**Virtual type**
Lists the virtual types a node becomes once its pattern matches. A single node can take on several virtual types.

**Include child node**
When on, the virtual type extends to the node plus all of its children. This lets you apply the change to a parent and every descendant without writing a separate rule per child.

Under **File name settings**, the choices available are:

**Virtual type**
Lists the virtual types a file becomes once its pattern matches.

**Graph type**
Pick one or more graph types the virtual type should target.

**Inclusive**
When on, the virtual type covers every selected graph node type. When off, it covers every graph node type left unselected.

### Examples

With these parameters you can shape how Asset Processor handles the `.fbx` files you bring in.

**Example Node name setting**
A node name inside a source asset file can be tied to a built-in Lumberyard virtual type.

1. Under **Node name setting**, for **Pattern**, enter **_lod1**.

1. For **Matcher**, enter **Postfix**.

1. For **Virtual type**, enter **LODMESH1** and check the **Include child nodes** box.

1. As Asset Processor handles the `.fbx` file, it scans for node names ending in **_lod1**. Matching nodes are tagged with the **LODMESH1** virtual type, and the change carries down to every child node.

**Example File name setting**
A file name inside a source asset file can be tied to a built-in Lumberyard virtual type.

1. Under **Node name setting**, for **Pattern**, enter **anim_**.

1. For **Matcher**, enter **Prefix**.

1. For **Virtual type**, enter **Ignore**.

1. For **Graph type**, enter **IAnimData** and check the **Inclusive** box.

1. As Asset Processor handles your files, it scans for file names starting with **anim_** that use the **IAnimData** graph type. Matching names are tagged with the **Ignore** virtual type.

### Configuring soft naming conventions

The conventions that ship preconfigured might not suit your pipeline. You're free to edit the existing ones, or add and remove them as you see fit.

**To change soft naming conventions**

1. In the System Entity Editor, under **Node name settings**, the options you can set are:

1. For **Pattern**, supply a value. The matcher tests this value against the file.

1. For **Matcher**, choose one of:
      + **PreFix**
      + **PostFix**
      + **Regex**

1. For **Virtual type**, choose one of:
      + **Ignore**
      + **LODMesh1** – **LODMesh5**
      + **PhysicsMesh**

1. For **Include child nodes**, state whether the virtual type reaches the node and its children.

1. Under **File name setting**, the options you can set are:

1. For **Pattern**, type a value. The matcher tests this value against the file.

1. For **Matcher**, choose one of:
      + **PreFix**
      + **PostFix**
      + **Regex**

1. For **Virtual type**, choose one of:
      + **Ignore**
      + **LODMesh1** – **LODMesh5**
      + **PhysicsMesh**

1. For **Graph type**, choose the graph types you want.

1. For **Inclusive**, state whether the virtual type reaches the graph node types you selected in the prior step. When off, it reaches the graphs left unselected.

1. To add a configuration, click the **+** icon.

1. For **Classes**, choose **File name setting** or **Node name setting**, then click **Save**.

1. To delete a configuration, click the **x** icon.

1. Click **Save**.

### Moving FBX files between projects

Soft naming conventions are tied to a single project, which means two projects can treat the same `.fbx` file in different ways.

**To process the FBX file the same way between projects**

1. Inside the **FBX Settings** tool, open the `.fbx` file you intend to relocate.

1. Click **Update** at least once, which produces a manifest (`.fbx.assetinfo`) file.

1. When you carry the `.fbx` file over to another project, bring the manifest file along too. Doing so keeps the `.fbx` processing identical no matter which soft naming conventions are in place.

## Using the LightingArc Sample

### Using the LightingArc Sample

The LightningArc Sample leans on the LightningArc gem to show off the assorted prescripted arc types.

![Image NOT FOUND]

**Topics**
+ [Enabling the Lightning Gem](gems-system-gem-lightning-arc-enabling.md)
+ [Placing Lightning Arc](gems-system-gem-lightning-arc-placing.md)
+ [Configuring the Lightning Arc](gems-system-gem-lightning-arc-configuring.md)
+ [Customizing a Lightning Arc Preset](gems-system-gem-lightning-arc-presets.md)

## ChatPlay Gem

### ChatPlay Gem

****

| --- |
|  ChatPlay has been retired and a later Lumberyard release will drop it entirely. Its successor is the [Twitch Chat API Gem].  |

Built on Twitch, gaming's largest social-video community, the Twitch ChatPlay Gem hands you an adaptable framework for scripting tailored exchanges between a streamer and the people watching. Through the Twitch chat channel, viewers can fire off chat commands, answer polls, and take surveys that ChatPlay wires up for you.

As one illustration, a `#cheer` chat command could be set up to kick off celebratory animations inside your game.

### Additional Links
+ [Intro to ChatPlay]

## EMotion FX Animation Gem

### EMotion FX Animation Gem

The **EMotion FX Animation Editor** character-animation toolset becomes available once you turn on the EMotion FX Animation gem. Driving character behaviour from animation graphs feels natural thanks to its node-based design. State machines and blend trees can be assembled hierarchically and visually, with parameter controls on hand for interactive testing. Motion extraction is what governs how a character moves.

Among the things you can author with the character-animation toolset are:
+ Transition conditions
+ Blend spaces
+ Sync tracking
+ Motion events
+ Mirroring animation
+ Controllers

`.fbx` files are read directly by the **Animation Editor**, which turns them into the `.actor` and `.motion` formats.

For more information, see [Create and animate characters](char-intro.md).

Switch this gem on for your project from the Project Configurator. For more information, see [Creating a Game Project in Lumberyard](configurator-projects.md#creating-a-game-project).

![[Image NOT FOUND]]

## Customizing a Lightning Arc Preset

### Customizing a Lightning Arc Preset

Your lightning arc entity can be tailored through the presets in the `lightningarceffects.xml` file. You're also free to duplicate an existing preset and tweak the copy to build presets of your own.

**To use a lightning arc preset**

1. Inside Lumberyard Editor, grab the **Select** tool and click the lightning arc entity you want to customize.

1. Within a text editor, open `\dev\Gems\LightningArc\Assets\libs\lightningarc\lightningarceffects.xml`, found under the Lumberyard root directory (`lumberyard_version\dev`).

1. Pick one of the presets already in the `lightningarceffects.xml` file (the part after **Arc name** in the example) and, back in Lumberyard Editor under **Entity Properties**, type that **Arc name** into the **ArcPreset** field.

For instance, type **ExtendedArc** or **KickSparks** — both existing preset names shown in the `lightningarceffects.xml` file below. Only part of the file appears here; open it on your own machine to read the whole thing.

```
      <LightningArc>

<Arc name="Default">
   		<param name="lightningDeviation" value="0.2" />
   		<param name="lightningFuzzyness" value="0.1" />
   		<param name="branchMaxLevel" value="1" />
   		<param name="branchProbability" value="2.0" />
   		<param name="lightningVelocity" value="0.6" />
   		<param name="strikeTimeMin" value="0.35" />
   		<param name="strikeTimeMax" value="0.35" />
   		<param name="strikeFadeOut" value="0.6" />
   		<param name="strikeNumSegments" value="6" /> 
   		<param name="strikeNumPoints" value="5" />
   		<param name="maxNumStrikes" value="6" />
   		<param name="beamSize" value="0.2" />
   		<param name="beamTexTiling" value="0.25" />
   		<param name="beamTexShift" value="0.05" />
   		<param name="beamTexFrames" value="4.0" />
   		<param name="beamTexFPS" value="15.0" />
   	</Arc>

<Arc name="ExtendedArc">
   		<param name="lightningDeviation" value="0.1" />
   		<param name="lightningFuzzyness" value="0.05" />
   		<param name="branchMaxLevel" value="1" />
   		<param name="branchProbability" value="10.0" />
   		<param name="lightningVelocity" value="0.25" />
   		<param name="strikeTimeMin" value="2.0" />
   		<param name="strikeTimeMax" value="2.0" />
   		<param name="strikeFadeOut" value="1.0" />
   		<param name="strikeNumSegments" value="6" /> 
   		<param name="strikeNumPoints" value="6" />
   		<param name="maxNumStrikes" value="5" />
   		<param name="beamSize" value="0.18" />
   		<param name="beamTexTiling" value="0.25" />
   		<param name="beamTexShift" value="0.05" />
   		<param name="beamTexFrames" value="4.0" />
   		<param name="beamTexFPS" value="18.0" />
   	</Arc>

<Arc name="KickSparks">
   		<param name="lightningDeviation" value="0.2" />
   		<param name="lightningFuzzyness" value="0.1" />
   		<param name="branchMaxLevel" value="1" />
   		<param name="branchProbability" value="3.0" />
   		<param name="lightningVelocity" value="16.0" />
   		<param name="strikeTimeMin" value="0.0" />
   		<param name="strikeTimeMax" value="0.05" />
   		<param name="strikeFadeOut" value="0.05" />
   		<param name="strikeNumSegments" value="6" /> 
   		<param name="strikeNumPoints" value="5" />
   		<param name="maxNumStrikes" value="6" />
   		<param name="beamSize" value="0.1" />
   		<param name="beamTexTiling" value="0.75" />
   		<param name="beamTexShift" value="0.15" />
   		<param name="beamTexFrames" value="4.0" />
   		<param name="beamTexFPS" value="15.0" />
   	</Arc>
   ```

**To create a new lightning arc preset**

1. Open up the `lightningarceffects.xml` file.

1. Copy an existing preset's text — everything from `<Arc name="Name">` through `</Arc>`, those tags included.

1. Drop the copy in at the file's end, just ahead of the `</LightningArc>` closing bracket.

1. Swap the **Arc name** for a custom preset name of yours, then tune the parameters below to suit.

The table that follows defines each parameter found in the `lightningarceffects.xml` file.

**Lightning Arc Entity Properties**

| Parameter | Description |
| --- | --- |
| **lightningDeviation** | How smooth the effect is, measured in meters. |
| **lightningFuzzyness** | How noisy the effect is, measured in meters. |
| **branchMaxLevel** | Set this to 2 or above to let child branches spring off the main beam and off other child beams. Keeping it at 0 or 1 is advised. |
| **branchProbability** | How likely a child branch is to spring off another beam segment. Consider these examples: [[See the AWS documentation website for more details]] |
| **lightningVelocity** | How fast a branch drifts upward from where it started once it's been set off. |
| **strikeTimeMin** | Shortest span a branch stays on screen. |
| **strikeTimeMax** | Longest span a branch stays on screen. |
| **strikeFadeOut** | How long the fade takes after a branch vanishes. Rather than fading via transparency, this shrinks the branch beamSize down to 0. |
| **strikeNumSegments** | Count of snaking segments produced. |
| **strikeNumPoints** | Points generated per segment to make the noisy look. Actual segment count comes out to `strikeNumSegments * strikeNumPoints`. When building the geometry, the code lays down a camera-aligned beam from exactly two triangles, so triangles per strike equal `strikeNumSegments*strikeNumPoint*2.` Because `maxNumStrikes` caps how many sparks can be live at once, a given effect's potential polygon count is `strikeNumSegments*strikeNumPoint*2*maxNumStrike.` Keep in mind that with the **LightningArc** entity every strike spawns another strike, so the full poly count of an effect can climb well beyond that. The game enforces hard ceilings on total lightning effects, strikes, and polygons that can't be exceeded. |
| **maxNumStrikes** | Firm cap on how many beam segments may be produced. |
| **beamSize** | How wide the generated beam is. Child beams come out half as wide. |
| beamTexTiling | Tiling scales with world size. At 2.0 the texture repeats twice per meter; at 0.25 it repeats once every 4 meters. |
| **beamTexShift** | How fast the U coordinate slides along. beamTexTiling touches only U, while V is worked out automatically to pick one of the texture's frames. |
| **beamTexFrames** | How many frames the animation has. |
| **beamTexFPS** | The multiframe animation's frames-per-second rate. |

## LmbrCentral Gem

### LmbrCentral Gem

Bundled inside the LmbrCentral gem is the code and the assets that core Lumberyard features depend on — animation, audio, Lumberyard Editor, rendering, scripting, and the rest.

![[The LmbrCentral gem for Lumberyard.]]

**Note**
On Lumberyard projects the LmbrCentral gem is mandatory and switched on by default.

## PhysX Characters

### PhysX Characters

Physics for your game's characters is what the PhysX Characters gem brings, tying into the EMotion FX **Animation Editor** system.

![[PhysX Characters gem in Lumberyard.]]

**Note**
The PhysX Characters gem won't enable until the [PhysX](gems-system-gem-physx.md) gem is on first.

These components arrive with the PhysX Characters gem:
+  **[PhysX Character Controller](component-physx-character-controller.md)**
+  **[PhysX Ragdoll](component-physx-ragdoll.md)**

For more information, see [Simulating physics behavior with the PhysX system](physx-intro.md).

## Scripted Entity Tweener Gem

### Scripted Entity Tweener Gem

The Scripted Entity Tweener gem drives entity animation in Lumberyard, and it really shines when applied to your game's UI entities. See [Scripted Tweener Entity System](ui-animating-tweener.md) for the details.

## Virtual Gamepad Gem

### Virtual Gamepad Gem

The Virtual Gamepad gem gives your game's UI touch-screen controls on mobile devices. Once it's enabled, you can drop the virtual gamepad components into your game's UI from the **UI Editor**.

**Topics**
+ [Configuring Virtual Gamepad Behavior](#gems-system-gem-virtualgamepad-behavior)
+ [Virtual Gamepad Component Properties](#gems-system-gem-virtualgamepad-properties)
+ [Displaying the Virtual Gamepad at Runtime](#gems-system-gem-virtualgamepad-displaying)

Bundled with the gem is a sample UI canvas you can either tailor to your own game or treat as a starting reference for a new one. To inspect this canvas in the [**UI Editor**](ui-editor-using.md), open `Gems\VirtualGamepad\Assets\UI\Canvases\VirtualGamepad\VirtualGamepad.uicanvas`.

Nothing caps how many active UI canvases may hold virtual gamepad components, so you can build as many virtual gamepad canvases as your situations call for — even several at once. You might, for instance, present a separate UI canvas on each half of the virtual gamepad.

**Example**
For a hands-on look at the Virtual Gamepad gem, launch the [Advanced_RinLocomotion Sample](animation-editor-rin-locomotion-sample.md) level out of the [Samples Project](sample-project-samples.md) on a touch-screen-capable device.

![[Provide your game with touch screen capabilities when played on a mobile device.]]

Reshaping the virtual gamepad's look and layout is a matter of building a new UI canvas or editing an existing one. For more on working with UI Canvases, see [Working with UI Canvases](ui-editor-creating-canvases.md).

### Configuring Virtual Gamepad Behavior

The virtual gamepad's behavior is set up inside the **UI Editor**.

**To configure virtual gamepad behavior**

1. In the **UI Editor**, drop the [UI components](ui-editor-components.md) **VirtualGamepadButton** and **VirtualGamepadThumbStick** onto the UI canvas.

1. For each component, pick an **Input Channel**.

![[Input Channel selection for the VirtualGamepadButton]]

For more on input within Lumberyard, see [Input in Amazon Lumberyard](input-intro.md).

To change which virtual gamepad input channels are on offer, edit the virtual gamepad's system component through the Project Configurator. See [Configuring Advanced Settings](configurator-advanced.md) for more.

![[Use the Project Configurator to modify the list of available virtual gamepad input channels.]]

### Virtual Gamepad Component Properties

Two components ship with the Virtual Gamepad gem for shaping input in your mobile games:

****VirtualGamepadButton****
**VirtualGamepadButton** carries a single property, **Input Channel**. Pick the input you want.

![[Input Channel selection for the VirtualGamepadButton.]]

****VirtualGamepadThumbstick****
**VirtualGamepadThumbstick** carries these properties:

![[VirutalGamepadThumbStick component properties]]
****
[[See the AWS documentation website for more details]]

### Displaying the Virtual Gamepad at Runtime

To bring the virtual gamepad up at runtime, write instructions that load its UI canvas. That can be done in C++, Lua, or Script Canvas. See [UICanvasManager](lua-scripting-ces-api-ui-uicanvasmanager.md) and [UICanvasComponent](lua-scripting-ces-api-ui-uicanvascomponent.md) for more.

In the Lua sample below, a virtual gamepad UI canvas is shown whenever touch-screen support is present.

```
local touchDevice =
    InputDeviceRequestBus.Event.GetInputDevice(InputDeviceId(InputDeviceTouch.name))
if (touchDevice and touchDevice:IsSupported()) then
    self.virtualGamepadCanvasId = UiCanvasManagerBus.Broadcast.LoadCanvas("UI/Canvases/VirtualGamepad/virtualgamepad.uicanvas");
end
```

This next Lua sample tests for a connected physical gamepad and, if it finds one, disables the virtual gamepad.

```
local gamepadDevice =
    InputDeviceRequestBus.Event.GetInputDevice(InputDeviceId(InputDeviceGamepad.name))
if (gamepadDevice and gamepadDevice:IsConnected()) then
    UiCanvasBus.Event.SetEnabled(self.virtualGamepadCanvasId, false);
end
```

The Lua script below switches the virtual gamepad back on when a physical gamepad is unplugged and off again when one is plugged in.

A working copy of this Lua script lives in the `lumberyard_version\dev\SamplesProject\AnimationSamples\Advanced_RinLocomotion\Scripts\Advanced_RinLocomotion.lua` file.

```
function Example:OnActivate()
    self.inputDeviceNotificationBus = InputDeviceNotificationBus.Connect(self);
end

function Example:OnInputDeviceConnectedEvent(inputDevice)
    if (inputDevice.deviceName == InputDeviceGamepad.name) then
        UiCanvasBus.Event.SetEnabled(self.virtualGamepadCanvasId, false);
    end
end

function Example:OnInputDeviceDisonnectedEvent(inputDevice)
    if (inputDevice.deviceName == InputDeviceGamepad.name) then
        UiCanvasBus.Event.SetEnabled(self.virtualGamepadCanvasId, true);
    end
end

function Example:OnDeactivate()
    if (self.inputDeviceNotificationBus) then
        self.inputDeviceNotificationBus:Disconnect();
    end
end
```
