# Default Dependencies For Lumberyard Projects, Audio System Overview, Using The Audio Controls Editor, Atl Controls Pane ...

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Default dependencies for Lumberyard projects; Audio System Overview; Using the Audio Controls Editor; ATL Controls Pane; Inspector Pane; Wwise Controls Pane; Audio Components; Audio Console Variables; ATL Controls; Adding Audio and Sound Effects.

## Default dependencies for Lumberyard projects

### Default dependencies for Lumberyard projects

Over the course of a Lumberyard project, you'll reuse assets across several levels, or hit assets that ought to be included whether or not they count as a strict dependency. To cover these cases, Lumberyard provides *default dependency files*, which name the assets always required when you bundle your project. Gems lean on default dependencies as well, to make certain their own critical assets always come along.

Default dependencies offer a handy way to list the assets that should be bundled for your project as a whole, and you can apply them when generating any asset list by passing `--addDefaultSeedListFiles`. Hand that argument to an asset bundler command and it gathers up the default dependencies belonging to the Lumberyard engine, the included gems, and your project.

### Default dependency file locations

Default dependency files come at four levels. Each path below is relative to `lumberyard_install\dev`:

****

| Default dependency | File path | Description |
| --- | --- | --- |
| Engine | Engine\Engine_Dependencies.xml | The dependencies packaged into every Lumberyard project. Edit this file only when a single installation produces multiple projects that all need to pull in a specific resource on which even baseline game functionality leans. |
| Gems | Gems\gem_name\Assets\gem_name_Dependencies.xml | The dependencies a named gem requires. As you author a new gem, list here whatever resources it needs regardless of whether a project ever uses them explicitly. Never edit the default dependency file of a gem you aren't writing or customizing yourself. |
| Project | project_name\project_name_Dependencies.xml | Dependencies spanning the whole project. This is the default dependency file you'll edit most often, and it should hold things like game-wide audio, configuration for pre-loading resources at launch, and any other assets that always have to ship with your project. When you create a new project, this dependency file is seeded from the ProjectTemplates\DefaultTemplate${ProjectName}${ProjectName}_Dependencies.xml template. |

**Important**
Don't confuse these with seed lists — they aren't, and commands that modify seed lists won't touch them. The Asset Processor consumes default dependencies to build seed lists in the cache. The Asset Bundler then collects those seed lists once you pass the `--addDefaultSeedListFiles` flag.
A further upshot is that any change to a default dependencies file has to be built by the Asset Processor before the Asset Bundler will see a refreshed seed list.

### Default dependencies file format

These files are written in XML and hold only two element types: `EngineDependencies` and `Dependency`. A default dependency file's root element should always read `<EngineDependencies version="1.0.0">`, with that exact value on the `version` attribute. The only children allowed under the `EngineDependencies` node are `Dependency` elements, and each needs two attributes: `path` and `optional`. `Dependency` elements have no children and no text content at all.

How a given `Dependency` node is handled follows from its attribute values:
+ `optional` – Set to either `true` or `false`, this states whether the bundling process treats the listed asset as strictly required. The common pattern is `true` for asset paths without wildcards and `false` for paths that contain one.
+ `path` – This is the path to the asset(s) to include, and it accepts the `*` wildcard character. A wildcard searches every subdirectory recursively.

Since wildcard matching can sweep up files you'd rather not include as defaults, you can add *exclusion paths*: Dependency entries whose path opens with a `:` character. Whatever falls under an exclusion path is kept out of the default dependencies.

What follows is a sample default dependency list for a project, commented so each node's contribution is clear:

```
<EngineDependencies versionnumber="1.0.0">
    <Dependency path="libs/particles/preloadlibs.txt" optional="true" />        
    <Dependency path="libs/gameaudio/wwise/*.xml" optional="false" />           
    <Dependency path=":libs/gameaudio/wwise/levels/*.xml" optional="false" />   
</EngineDependencies>
```

## Audio System Overview

### Audio System Overview

Lumberyard's audio system is built from Gems, components, and content.

### Gems

Lumberyard provides two audio Gems:
+ **AudioSystem**
+ **AudioEngineWwise**

AudioEngineWwise is the audio engine implementation Lumberyard supplies for Audiokinetic Wwise. What an audio engine implementation does is take the generic state requests of the Audio Translation Layer (ATL) and turn them into concrete calls on the audio middleware API. On top of that, it stands up the file-I/O and memory-allocation hooks at the low level that the audio middleware depends on.

The AudioEngineWwise Gem leans on the AudioSystem Gem. Enabling both is the recommended path to working audio, though the AudioSystem Gem stands alone with no dependencies and can run by itself. That keeps the door open for other audio middleware Gems to be written and swapped in for AudioEngineWwise.

Lumberyard audio Gems are made up of these modules:

****

| Module | Description |
| --- | --- |
| Audio System | Belongs to the Audio System Gem. Holds the audio translation layer (ATL) code and tracks the state of Lumberyard's audio system. Most of it runs on the audio thread, while also syncing up with the main thread. |
| Audio System Editor | A Lumberyard Editor plugin within the Audio System Gem. Houses the **Audio Controls Editor** (ACE) for creating and managing ATL controls. |
| Audio Engine Wwise | Belongs to the Audio Engine Wwise Gem. Carries the implementation of `AudioSystemImplementation` interfaces for Wwise and all the Audiokinetic APIs. It's the sole module linked against the Wwise SDK, and it can be set up to use either Wwise LTX or the full Wwise. |
| Audio Engine Wwise Editor | A Lumberyard Editor plugin within the Audio Engine Wwise Gem. This extra module is the one the **Audio Controls Editor** loads whenever Lumberyard runs on Wwise. |

### Components

The core audio components in Lumberyard Editor let you fire off sound effects, play ambient music, shift sound variables through RTPC, add environmental effects, drop listeners that stand in as virtual microphones, and more. For the full roster, see [Audio Components](audio-components.md).

### Content

Lumberyard audio comes with the following content:

****

| Content | Description |
| --- | --- |
| Media | At runtime Lumberyard loads soundbanks along with loose media. Those media files are compiled and produced by the audio middleware authoring tools. |
| Project | The audio middleware authoring tools rely on a project to organize source audio files, tweak sounds and settings, and turn out runtime-ready media. The Audio Controls Editor draws on that project too, helping map ATL controls onto their audio middleware counterparts. |
| ATL Libraries | While mapping ATL controls onto their audio middleware counterparts, the audio system spits out ATL libraries stored as XML files. At startup Lumberyard loads these and seeds the ATL with runtime data so the game can drive the audio system. |

## Using the Audio Controls Editor

### Using the Audio Controls Editor

Whatever actions, events, and parameters your game has to hand off to the audio system are carried there by Audio Translation Layer (ATL) controls. Inside whichever middleware you picked (Wwise or Wwise LTX), each ATL control maps to one or more of that middleware's own controls. Authoring those controls, and forging the links that bind the ATL side to the middleware side, is what the **Audio Controls Editor** is for.

**To open the Audio Controls Editor**
+ From Lumberyard Editor, follow the **Tools**, **Other**, **Audio Controls Editor** menu path.

The **Audio Controls Editor** breaks down into three areas:

1. [ATL Controls Pane](audio-atl-editor-atl-controls.md) – A hierarchical listing of the controls that already exist in your project. Which kind each control is gets signalled by its icon.

1. [Inspector Pane](audio-atl-editor-inspector.md) – Surfaces the properties of whatever control you have highlighted over in the **ATL Controls** pane.

1. [Wwise Controls Pane](audio-atl-editor-middleware.md) – The controls authored within the middleware application itself, such as Wwise or the Wwise LTX Authoring Tool.

## ATL Controls Pane

### ATL Controls Pane

A range of control types lives in the **ATL Control** pane, and the icon next to each one flags its kind. The control's name is yours to customize.

**Audio Controls**

| Audio Control Type | Icon | Description |
| --- | --- | --- |
| Trigger | ![[Image NOT FOUND]] | Containers wired to events over in the audio middleware. The events you author can carry out actions like starting or stopping sounds, muting or unmuting buses, and so forth. To audition a trigger, right-click it and pick **Execute Trigger**, or simply hit the spacebar. |
| RTPC | ![[Image NOT FOUND]] | The game logic keeps refreshing a Real-Time Parameter Control (RTPC), a floating-point value, as time goes on. Each RTPC connects to a middleware parameter that drives and modulates the qualities of a sound. |
| Switch | ![[Image NOT FOUND]] | A variable the game logic can put into any one of several defined states, called switch states. For instance, a SurfaceType switch might carry the values Rock, Sand, or Grass. |
| Environment | ![[Image NOT FOUND]] | Set environments on audio objects to govern how much environmental effect, such as reverb or echo, gets applied. |
| Preload | ![[Image NOT FOUND]] | Preloads link to sound banks, the audio files that bundle packaged audio data. Inside that data you find both the signal content and its metadata. |

**To display a limited subset of control types**

1. Within the **Audio Controls Editor**, choose **Filters**.

1. Tick or untick the control types you want.
![[Select or clear the control types.]]

**To add a new control**

1. Choose **Add**.

1. Pick which control type you'd like to add.
![[Select the type of control you want to add.]]

## Inspector Pane

### Inspector Pane

The **Inspector** pane is where the properties of the control you highlighted back in the **ATL Controls** pane become editable. From here you can rename the control's **Name**, choose a **Scope**, and revise its **Connected Controls**.

![[Modify controls in the Inspector pane of the Audio Controls Editor.]]

Each property you're able to edit from the **Inspector** pane is described in the table that follows.

**Inspector Properties**

| Property | Description |
| --- | --- |
| Name | The control's name; renaming happens over in the **ATL Controls** pane. |
| Scope | A control can be scoped either globally or to a single level. Give it a global scope and it persists for the whole game session, used in the current level or not. Pin the scope to one specific level instead, and the control lives only while that level is loaded. The latter eases pressure on low-memory hardware, since controls load solely in the levels that call for them. |
| Auto Load | Preloads only. Switch on **Auto Load** and whatever this control preloads becomes reference counted, so a single shared copy covers every user instead of one apiece. |
| Preloaded Soundbanks | Preloads only. A preload's soundbanks can differ from one platform to the next. Sort soundbanks into separate groups, then over in the **Platforms** field pick which group loads for each platform you target. |
| Platforms | Preloads only. This is where you nominate which soundbank group loads per platform, and one group can serve several platforms at once. |
| Connected Controls | Houses the middleware controls that are wired to your control. |

**Note**
The **Auto Load**, **Preloaded Soundbanks**, and **Platforms** properties show up only for a control that happens to be a **Preload**.

## Wwise Controls Pane

### Wwise Controls Pane

Everything in the **Wwise Controls** pane belongs to the middleware itself.

**To filter displayed controls**
+ Inside the **Audio Controls Editor**, under **Wwise Controls**, type your search term into the **Search** bar.

**To hide controls that are already assigned**
+ Turn on **Hide Assigned**. Whatever stays unassigned is shown in orange text.

**To create connections between ATL controls and middleware-specific controls**
+ From the **Wwise Controls** pane, drag a control across onto the **Connected Controls** region of the **Inspector** pane.

![[Drag the selected control to the Connected Controls area of the Inspector pane.]]

**To create a control**

1. From the **Wwise Controls** pane, drag a middleware control over into the **ATL Controls** pane.
![[Drag a middleware control directly into the ATL Controls pane to create a new control.]]

What this yields is a fresh control bearing the same name as the middleware control, with the two wired together for you automatically.

1. Preview the control by choosing **File**, **Save All**.

## Audio Components

### Audio Components

Turn to these audio components whenever you need to drop sounds into a level and configure them:
+ [**Audio Area Environment**](component-audio-area-environment.md) – Gives entities travelling through and around a shape the ability to pick up environment effects on any sounds they set off. A shape component has to accompany it for the audio area environment component to work.
+ [**Audio Environment**](component-audio-environment.md) – Unlocks the Audio Translation Layer (ATL) environment features, your route to laying down environmental effects, reverb or echo among them.
+ [**Audio Listener**](component-audio-listener.md) – Sets a virtual microphone down in the environment. Serving as the sink that collects sound sources in the virtual world, the listener is what 3D audio rendering is computed against, relative to its world transform. You can dial in its position and rotation each on their own.
+ [**Audio Preload**](component-audio-preload.md) – Loads and unloads ATL preloads, the things that hold references to soundbanks.
+ [**Audio Proxy**](component-audio-proxy.md) A mandatory dependency the moment an entity carries more than one audio component. It plays the part of a proxy audio object wrapped up inside a component. Picture an entity holding both an audio trigger component and an audio rtpc component; the two talk to the very same audio object by way of this audio proxy component.
+ [**Audio RTPC**](component-audio-rtpc.md) Supplies basic Real-Time Parameter Control (RTPC) functionality. Such a control is a named variable the audio system reads in a host of ways, letting developers push its value from the game at run time for live tweaking of sounds.
+ [**Audio Switch**](component-audio-switch.md) – Supplies basic Audio Translation Layer (ATL) switch functionality. Through switches (and switch states) you declare an entity's state. The audio middleware reads those states, reshapes how sounds behave, and plays the fitting ones.
+ [**Audio Trigger**](component-audio-trigger.md) – Supplies basic play and stop features, letting you wire up Audio Translation Layer (ATL) play and stop triggers to fire on demand. An audio trigger also lets the player run or halt audio triggers by name on entities.

Related topics:
+ [Microphone Gem](gems-system-gem-microphone.md)
+ [Cloud Canvas Cloud Gems](gems-system-gem-aws-cloud-gems.md)
+ [Text to Speech Cloud Gem (Using Amazon Polly)](cloud-canvas-cloud-gem-text-to-speech-intro.md)
+ [Speech Recognition Cloud Gem](cloud-canvas-cloud-gem-speech-recognition-intro.md)

## Audio Console Variables

### Audio Console Variables

The console variables listed here are the ones you can use with the Lumberyard Audio system.

**s_ATLPoolSize**
Gives, in KB, the size of the memory pool the audio translation layer (ATL) draws on.
Default values: PC = 8192, Mac = 8192, Linux = 8192, iOS = 8192, Android = 4096

**s_AudioEventPoolSize**
Fixes how many audio events get preallocated.
Default values: PC = 512, Mac = 512, iOS = 128, Android = 128

**s_AudioLoggingOptions**
Switches the logging of audio-related messages on or off.
Default values: 0 (disabled), a = Errors, b = Warnings, c = Comments

**s_AudioObjectsDebugFilter**
Lets you narrow the displayed audio objects down to those matching a search string.
Default value: "" (all)

**s_AudioObjectPoolSize**
Fixes how many audio objects, plus their matching audio proxies, get preallocated.
Default values: PC = 2048, Mac = 2048, iOS = 256, Android = 256

**s_AudioProxiesInitType**
Acts as a global override. Once set, it dictates whether AudioProxies come up synchronously or asynchronously. Think of it as a performance lever, since bringing AudioProxies up asynchronously leans far less on the calling thread. The trade-off: pick asynchronous and audio playback arrives with a delay.
Values: 0 = AudioProxy-specific initialization; 1 = Initialize synchronously; 2 = Initialize asynchronously.
Default value: 0 (all platforms)

**s_AudioTriggersDebugFilter**
Lets you narrow the displayed audio triggers down to those matching a search string.
Default value: "" (all)

**s_DrawAudioDebug**
Paints AudioTranslationLayer-related debug data onto the screen.
Values:
+ 0: No audio debug info on the screen
+ a: Draw spheres around active audio objects
+ b: Show text labels for active audio objects
+ c: Show trigger names for active audio objects
+ d: Show current states for active audio objects
+ e: Show RTPC values for active audio objects
+ f: Show Environment amounts for active audio objects
+ g: Draw occlusion rays
+ h: Show occlusion ray labels
+ i: Draw sphere around active audio listener
+ v: List active Events
+ w: List active Audio Objects
+ x: Show FileCache Manager debug info
+ y: Show memory pool usage info for the audio impl

**s_ExecuteTrigger**
Runs an Audio Trigger. Name the audio trigger to run in the first argument; the second, optional, is an audio object ID. Supply that second argument and the trigger fires on the audio object carrying that ID; leave it out and it fires on the global audio object.

**s_FileCacheManagerDebugFilter**
Lets you narrow the display to particular AFCM entry kinds, namely Globals, Level Specifics, and Volatiles.
Values: Default = 0 (all); a = Globals; b = Level Specifics; c = Volatiles

**s_FileCacheManagerSize**
Gives, in KB, how much heap memory the AFCM sets aside.
Default values: PC = 393216, Mac = 393216, Linux = 393216, iOS = 2048, Android = 73728

**s_FullObstructionMaxDistance**
Past this distance from the listener, a sound's obstruction value begins tapering off with range.
Default value: 5 m

**s_IgnoreWindowFocus**
Set it to 1 and the sound system keeps playing even once the Editor or Game window drops focus.
Default value: 0 (off)

**s_OcclusionMaxDistance**
Any sound farther from the listener than this skips obstruction/occlusion calculation. Drop the value to 0 to turn those calculations off entirely.
Default value: 500 m

**s_OcclusionMaxSyncDistance**
Sounds closer to the listener than this run their physics rays synchronously; everything beyond runs asynchronously, a possible performance gain.
Default value: 10 m

**s_PositionUpdateThreshold**
An audio object stays silent toward the audio system on position until it has moved at least this far.
Default: 0.1 (10 cm)

**s_SetRtpc**
Assigns a value to an Audio Rtpc. The first argument is the audio RTPC's name, the second the float value to assign, and the third an optional audio object ID. Hand in that third argument and the RTPC lands on the audio object with that ID; otherwise it lands on the global audio object.

**s_SetSwitchState**
Pushes an audio switch into a given state. The first argument names the audio switch, the second names the switch state to apply, and the third is an optional audio object ID. Provide that third argument and the switch is set on the audio object with that ID; otherwise it is set on the global audio object.

**s_ShowActiveAudioObjectsOnly **
When audio object names get painted on screen, this picks between showing every registered audio object and showing only those tied to active audio triggers.
Default value: 1 (active only)

**s_StopTrigger**
Halts an audio trigger. Name the audio trigger to stop in the first argument; the second, optional, is an audio object ID. Pass that second argument and the trigger halts on the audio object with that ID; otherwise it halts on the global audio object.

**s_VelocityTrackingThreshold**
An audio object withholds any `object_speed` RTPC update from the audio system until its velocity has shifted by at least this much.
Default value: 0.1 (10 cm/s)

## ATL Controls

### ATL Controls

For its conversation with the audio middleware, the game leans on Audio Translation Layer (ATL) controls. Every ATL control points at some piece of data that was authored inside the middleware's own authoring tool. That layer of abstraction is what lets you reshuffle the mappings quickly, with no need to revise how the game integrates its controls.

For the complete roster of audio control types, see [ATL Controls Pane](audio-atl-editor-atl-controls.md).

### ATL Default Controls

Out of the box, the **Audio Controls Editor** spins up the ATL controls below on its own. You'll find them sitting in the `default_controls` folder.

![[ATL controls that the Audio Controls Editor automatically creates by default.]]

**Default ATL Controls**

| Name | Description |
| --- | --- |
| do_nothing | A trigger serving as a blank event slot where `play`/`stop` trigger pairs can be dropped in. Set `do_nothing` on the `stop` trigger and the `play` trigger won't halt of its own accord. |
| get_focus | A trigger fired whenever the application window in Lumberyard Editor regains focus. |
| lose_focus | A trigger fired whenever the application window in Lumberyard Editor drops focus.  Want the `get_focus` and `lose_focus` triggers off? Use the console command `s_IgnoreWindowFocus` = `1`. That's handy while remote-connecting Wwise Profiler, keeping audio playing even as the Wwise Authoring Tool application holds focus. |
| mute_all | A trigger fired when you choose **Mute Audio**, found on the lower menu bar of Lumberyard Editor. |
| unmute_all | A trigger fired when you choose **Mute Audio**, found on the lower menu bar of Lumberyard Editor. |
| object_speed | An RTPC control updated to track the speed of its associated entity in the level. Per-entity speed calculation is something you switch on through the `object_velocity_tracking` control. |
| object_velocity_tracking | A switch for turning the per-entity calculation of `object_speed` on or off. Wiring this switch to the audio middleware isn't necessary, since the data it carries is Lumberyard-specific. |
| ObstructionOcclusionCalculationType | A switch that selects an entity's obstruction-and-occlusion calculation method. The switch state values it offers are `Ignore`, `SingleRay`, and `MultiRay`. Wiring this switch to the audio middleware isn't necessary, since the data it carries is Lumberyard-specific. |

## Adding Audio and Sound Effects

### Adding Audio and Sound Effects

Between Lumberyard and any third-party audio middleware sits an audio translation layer (ATL), so you can build and revise your audio implementation without touching the game logic. Game logic talks only to ATL controls, and those map onto their audio middleware counterparts by way of the Audio Controls Editor. To play a sound, for instance, the game fires an ATL trigger that has been mapped to a 'Play' event in the audio middleware.

For its audio pipeline, Lumberyard supports the Audiokinetic Wave Works Interactive Sound Engine (Wwise), a solution you can use to craft compelling soundscapes for your game. Right out of the box, Lumberyard arrives pre-configured with Wwise LTX, a free and compact edition of Wwise.

For more information, see [Setting up Wwise LTX](audio-wwise-using.md).

Wwise is industry-standard audio middleware, though its full-featured edition isn't free. Licensing and pricing details live at .

**Topics**
+ [Audio System Overview](audio-architecture.md)
+ [Audio Translation Layer](audio-translation-layer.md)
+ [Audiokinetic Wwise](audio-wwise.md)
+ [Audio Components](audio-components.md)
+ [Audio Console Variables](audio-console-commands.md)
