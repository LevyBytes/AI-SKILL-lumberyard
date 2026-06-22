# Gem Configuration Examples, Landscape Canvas Gem, Programming With Gems, Cryentity Removal Gem ...

> Lumberyard Entities, Components, Slices, and Prefabs reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Gem Configuration Examples; Landscape Canvas Gem; Programming with Gems; CryEntity Removal Gem; Camera Framework Gem; Sky Clouds Gem; Fast Noise Gem; Gestures Gem; Input Management Framework Gem.

## Gem Configuration Examples

### Gem Configuration Examples

Below are sample configurations for gems together with their `wscript` files.

**Contents**
+ [Gem with a GameModule](#gem-with-game-module-only)
+ [Gem with a GameModule and Name](#gem-with-game-module-name)
+ [Gem with a StaticLib and Name](#gem-with-static-library)
+ [Gem with an EditorModule and Name](#gem-with-editor-module)
+ [Gem with an EditorModule that Extends a GameModule](#gem-with-editor-module-extends-game-module)
+ [Gem with a StaticLib and Standalone Module](#gem-with-standalone-module-static)
+ [Gem with a Header Only Library with Unit Testing](#gem-with-header-only-library-with-unit-testing)
+ [Gem with a StaticLib Only and Unit Testing](#gem-with-static-library-unit-testing)

### Gem with a GameModule

In this sample, the gem registers a single module of type `GameModule`.

```
{
    "GemFormatVersion": 4,
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "1.0.0",                         // Required
    "Modules": [                                // Optional
        {
            "Type": "GameModule"                // Required
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):

bld.DefineGem(
        # The following are the default settings, and do not need to be specified (unless changes are preferred)
        # target    = ['MyGem'],
        # file_list = ['mygem.waf_files'],
        # vs_filter = ['Gems'],
    )
```

### Gem with a GameModule and Name

In this sample, the gem holds one `GameModule` and gives that module a name.

```
{
    "GemFormatVersion": 4,                      // Required
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "1.0.0",                         // Required
    "Modules": [                                // Optional
        {
            "Type": "GameModule",               // Required
            "Name": "Components"                // Required
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):

bld.DefineGem(
        Components = dict(
            # The following are the default settings, and do not need to be specified (unless changes are preferred)
            # target    = ['MyGem.Components'],
            # file_list = ['mygem_components.waf_files'],
            # vs_filter = ['Gems'],
        ),
    )
```

### Gem with a StaticLib and Name

In this sample, the gem holds one `StaticLib` module and gives that module a name.

```
{
    "GemFormatVersion": 4,                      // Required
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "1.0.0",                         // Required
    "Modules": [                                // Optional
        {
            "Type": "StaticLib",                // Required
            "Name": "HelperCode"                // Required
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):

bld.DefineGem(
        HelperCode = dict(
            # The following are the default settings, and do not need to be specified (unless changes are preferred)
            # target    = ['MyGem.HelperCode'],
            # file_list = ['mygem_helpercode.waf_files'],
            # vs_filter = ['Gems'],
        ),
    )
```

### Gem with an EditorModule and Name

In this sample, the gem holds one `EditorModule` and gives the module a name.

```
{
    "GemFormatVersion": 4,                      // Required
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "1.0.0",                         // Required
    "Modules": [                                // Optional
        {
            "Type": "EditorModule",             // Required
            "Name": "Editor"                    // Required
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):

bld.DefineGem(
        Editor = dict(
            # The following are the default settings, and do not need to be specified (unless changes are preferred)
            # target    = ['MyGem.Editor'],
            # file_list = ['mygem_editor.waf_files'],
            # vs_filter = ['Gems'],
            # platforms = ['win', 'darwin'],
            # configurations = ['debug', 'debug_test', 'profile', 'profile_test'],
        ),
    )
```

### Gem with an EditorModule that Extends a GameModule

In this sample, the gem holds two module types, `GameModule` and `EditorModule`, names both, and has the `EditorModule` extend the other.

```
{
    "GemFormatVersion": 4,                      // Required
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "1.0.0",                         // Required
    "Modules": [                                // Optional
        {
            "Type": "GameModule",               // Required
            "Name": "Components"                // Optional
        },
        {
            "Type": "EditorModule",            // Required
            "Name": "Editor",                  // Required
            "Extends": "Components"            // Optional
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):

bld.DefineGem(
        Components = dict(
            # The following are the default settings, and do not need to be specified (unless changes are preferred)
            # target    = ['MyGem.Components'],
            # file_list = ['mygem_components.waf_files'],
            # vs_filter = ['Gems'],
            defines     = ['MY_GEM'],
            use         = ['AzCore'],
        ),
        Editor = dict(
            # The following are the default settings, and do not need to be specified (unless changes are preferred)
            # target    = ['MyGem.Editor'],
            # file_list = ['mygem_components.waf_files', 'mygem_editor.waf_files'],
            # vs_filter = ['Gems'],
            # platforms = ['win', 'darwin'],
            # configurations = ['debug', 'debug_test', 'profile', 'profile_test'],
            # defines   = ['MY_GEM'], # this is inherited from Components
            use         = ['AzToolsFramework'], # This overrides the Components module's 'use', so only 'AzToolsFramework' is 'use'd
        ),
    )
```

### Gem with a StaticLib and Standalone Module

In this sample, the gem carries a `StaticLib` module and a `Standalone` module, each given a name.

```
{
    "GemFormatVersion": 4,
    "Uuid": "089562a2cbbd41749b359f85fa04f1c9",
    "Name": "CrashReporting",
    "DisplayName": "CrashReporting",
    "Version": "0.1.0",
    "Summary": "Enable external crash reporting for a game project",
    "Tags": ["Untagged"],
    "IconPath": "preview.png",
    "Modules": [
        {
            "Type": "StaticLib",
            "Name": "StaticLibrary"
        },
        {
            "Type": "Standalone",
            "Name": "Uploader"
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):

bld.DefineGem(
        StaticLibrary = dict(
            platforms   = ['win'],

includes    = ['.', 'Include'],
            file_list   = ['crashreporting_static.waf_files'],
            win_file_list = ['crashreporting_static_win.waf_files'],
            use         = ['CrashHandler']
        )
    )

uploader_file_list =  ['game_crash_uploader.waf_files']
    platform = bld.env['PLATFORM']

if platform == 'project_generator':
        uploader_file_list.append('game_crash_uploader_win.waf_files')
        uploader_file_list.append('game_crash_uploader_unimplemented.waf_files')
    elif platform in ['win_x64_vs2017', 'win_x64_vs2019']:
        uploader_file_list.append('game_crash_uploader_win.waf_files')
    else:
        uploader_file_list.append('game_crash_uploader_unimplemented.waf_files')

bld.CryQtApplication(

# Settings
        target          = 'CrashReporting.Uploader',
        output_file_name = 'GameCrashUploader',
        file_list       = uploader_file_list,
        vs_filter       = 'Gems',
        includes        = ['Include'],
        platforms       = ['win'],
        configurations  = ['all'],
        use             = ['CrashUploaderSupport', 'AzCore'],
        disable_pch     = True,
        win_lib         = [ 'rpcrt4', 'version', 'powrprof', 'winhttp', 'user32', 'advapi32' ]
    )
```

### Gem with a Header Only Library with Unit Testing

In this sample, the gem carries a `Standalone` module set up for unit testing.

```
{
    "GemFormatVersion": 4,                      // Required
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "1.0.0",                         // Required
    "Modules": [                                // Optional
        {
            "Type": "Standalone",               // Required
            "Name": "Lib"                       // Optional
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):
    bld.CryEngineModule(
            # The following are the default settings, and do not need to be specified (unless changes are preferred)
            # target    = ['MyGem.Lib'],
            # file_list = ['mygem_lib.waf_files'],
            # vs_filter = ['Gems'],
            test_all_file_list = ['mygem_lib_tests.waf_files'],
            platforms   = ['win', 'darwin'],
            configurations = ['debug_test', 'profile_test'],
    )
```

**Note**
While the gem has to be listed in your project's `gems.json`, it should be taken out of the `game.xml` and `editor.xml` files.
In Project Configurator, create the gem and apply the edits to its `gem.json` and `wscript` files.
Then do one of the following:
Within a command line window, go to the `lmbr.exe` file and run the command below.

```
      lmbr projects populate-appdescriptors
      ```
Or, in a text editor, remove the gem's entries from the `game.xml` and `gem.xml` files.

### Gem with a StaticLib Only and Unit Testing

In this sample, the gem carries a `StaticLib` module plus a `Standalone` module for unit testing.

```
{
    "GemFormatVersion": 4,                      // Required
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6", // Required
    "Name": "MyGem",                            // Required
    "Version": "0.1.0",
    "Modules": [
        {
            "Name": "StaticLibrary",
            "Type": "StaticLib"
        },
        {
            "Name": "UnitTestModule",
            "Type": "Standalone",
            "Extends": "StaticLibrary"
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):
    bld.DefineGem(
        StaticLibrary = dict(
            # The following are the default settings, and do not need to be specified (unless changes are preferred)
            # target    = ['MyGem.Lib'],
            # file_list = ['mygem_lib.waf_files'],
            # vs_filter = ['Gems'],
        )
    )

bld.CryEngineModule(
        # The following are the default settings, and do not need to be specified (unless changes are preferred)
        # vs_filter = ['Gems'],
        target          = 'TestGem.UnitTestModule',
        output_file_name = 'TestGemUnitTests',
        file_list = ['mygem_tests.waf_files'],
        platforms   = ['win', 'darwin'],
        configurations = ['debug_test', 'profile_test']
    )
```

**Note**
While the gem has to be listed in your project's `gems.json`, it should be taken out of the `game.xml` and `editor.xml` files.
In Project Configurator, create the gem and apply the edits to its `gem.json` and `wscript` files.
Then do one of the following:
Within a command line window, go to the `lmbr.exe` file and run the command below.

```
      lmbr projects populate-appdescriptors
      ```
Or, in a text editor, remove the gem's entries from the `game.xml` and `gem.xml` files.

## Landscape Canvas Gem

### Landscape Canvas Gem

****

| --- |
| This capability ships as a preview release and may change. |

The Landscape Canvas Gem delivers the Landscape Canvas Editor, a node-graph tool for authoring dynamic vegetation workflows that drive vegetation areas. It marks a big step up from the older component-based dynamic vegetation system, since you can now oversee and edit every input from a single spot and clearly trace the data flow as you build dynamic vegetation. Because the Landscape Canvas Editor borrows the same UI and UX conventions as Script Canvas, it feels intuitive and familiar.

![White Box component interface.]

**Note**
Landscape Canvas stays backwards compatible. Any Dynamic Vegetation content you authored earlier is parsed automatically, and a graph is generated for you from your existing levels.

Landscape Canvas offers five node groups that line up with the components you'd formerly have used to assemble dynamic vegetation: **Gradient Modifiers**, **Gradients**, **Shapes**, **Utilities**, and **Vegetation Areas**. The flow is to create a fresh landscape canvas asset, then lay out and wire nodes on the canvas to compose a workflow for a vegetation area.

### Enable the Landscape Canvas Gem

Before the **Landscape Canvas** Editor will be available in Lumberyard, you have to build and set up your project with the Landscape Canvas Gem turned on.

1. Through Project Configurator, add the **Landscape Canvas Gem** to your project.
**Note**
The following Gems are prerequisites for the Landscape Canvas Gem.
LmbrCentral
Vegetation
GraphCanvas
GraphModel
GradientSignal
SurfaceData

1. Set up your project.

**lmbr_waf configure**

1. Build your project.

**lmbr_waf build_*win_x64_vs2019*_profile -p all --progress**

To learn more about Gems, see the [Gems documentation](gems-system-gems.md).

## Programming with Gems

### Programming with Gems

The modular gems system is the management framework for sharing code and art assets across Lumberyard game projects. It's built from gem packages that you reach and administer through the [Project Configurator](configurator-intro.md) or [`Lmbr.exe`](lmbr-exe.md). With gems you can fold extra functionality into a project — code, art, scripts, supporting files, even references to other gems.

**Topics**
+ [Gem Structure](gems-system-structure.md)
+ [Adding C++ Code to a Lumberyard Game with Gems](component-entity-system-pg-gems-code.md)
+ [Using AZ Modules to Initialize Gems](az-modules-intro.md)

## CryEntity Removal Gem

### CryEntity Removal Gem

The CryEntity Removal gem lets you switch off every legacy feature inside Lumberyard Editor. Such features carry a *legacy* label in the editor and are slated for eventual removal. The set includes:
+ [Database View](level-database-view.md) (Legacy)
+ [Object Selector] (Legacy)
+ [Layer Editor] (Legacy)
+ Rollup Bar(Legacy)
+ Asset Browser (Legacy)

With the gem on, Lumberyard Editor surfaces only the features and tools tied to the new component entity system. For more, see [Working with component entities](component-intro.md).

The gem ships off by default. For details on turning gems on, see [Add modular features and assets with Gems](gems-system-gems.md).

![The CryEntity Removal gem disables all legacy features and tools in Lumberyard Editor.]

**Note**
Turning the gem on and opening Lumberyard Editor prompts you to migrate your legacy entities (CryEntities) over to the new component entity system. Once an entity has been converted, there's no path back to a legacy entity. For details on converting, see [Converting Entities with the Legacy Converter](component-entity-data-converter.md).
To bring the legacy features back, head to the Project Configurator and switch off the CryEntity Removal gem; reloading Lumberyard Editor restores them.
Projects made with Lumberyard 1.12 or later have the CryEntity Removal gem on by default. Switch it off if you want the legacy features.

## Camera Framework Gem

### Camera Framework Gem

The Camera and Camera Framework Gems form a foundation on which you can construct more elaborate camera systems. This gem ships the [Camera](component-camera.md) and the [Camera Rig](component-camera-rig.md), which pair up to define a basic camera and its control rig. Three distinct behaviors let you tailor the camera rig component:
+ Target acquiring behavior
+ Target transform modifying behaviors
+ Final camera transform modifying behaviors

## Sky Clouds Gem

### Sky Clouds Gem

Detailed, believable clouds and weather come to your levels by way of the Sky Clouds gem. Two shading paths are available: a lightweight sprite-based approach, or richer voxelized 3D volume rendering.

Turning the Sky Clouds gem on for a project is covered in [Add modular features and assets with Gems](gems-system-gems.md).

Details on authoring clouds and dropping them into a level live in [Sky Cloud](component-sky-cloud.md).

Topics that go deeper — tuning cloud shading parameters, layering in 3D cloud shadows, and authoring 3D cloud templates — are gathered in [Adding Clouds](weather-clouds-intro.md).

**Example**

![[Example clouds from the Sky Clouds gem in Lumberyard.]]

## Fast Noise Gem

### Fast Noise Gem

****

| --- |
| Currently shipping as a [preview] release, this feature may still change.  |

Drawing on the open-source third-party [FastNoise] library, the **FastNoise Gradient **Gem brings an assortment of fast noise-generation algorithms into Amazon Lumberyard. Such noise is handy for procedurally producing game content.

What the **FastNoise Gradient **Gem ships is the [FastNoise Gradient](component-gradients-fastnoise.md) component, which surfaces its noise algorithms as **Gradient signals**. That makes the noise usable by anything built on the **Gradient Signal Gem** — **Vegetation** being one example.

A gradient signal carries a value somewhere between 0.0 and 1.0, mapped onto world-space positions for you. The usual way to picture them is as greyscale imagery or as waveforms.

Examples of noise algorithms:

![[Perlin Noise]]

![[Cellular Noise.]]

![[White Noise]]

### Enable the FastNoise Gradient Gem

Before the FastNoise Gradient component shows up in Lumberyard, your project has to be built and configured with the FastNoise Gradient Gem switched on.

**To enable the FastNoise Gradient Gem**

1. Through Project Configurator, attach the FastNoise Gradient Gem to your project.

1. Configure your project. Use the following command.

```
   lmbr_waf configure
   ```

1. Build your project. Use the following command.

```
   lmbr_waf build_win_x64_vs2019_profile -p all --progress
   ```

For more information on Gems, see the [Gems documentation](gems-system-gems.md).

## Gestures Gem

### Gestures Gem

Recognizing the usual gesture-style inputs is what the Gestures gem is for, covering:
+ Tap or click – Single-touch, discrete gesture
+ Drag or pan – Single-touch, continuous gesture
+ Hold or press – Single-touch, continuous gesture
+ Swipe – Single-touch, discrete gesture
+ Pinch – Multiple-touch, continuous gesture
+ Rotate – Multiple-touch, continuous gesture

Either touch or mouse input will register the single-touch gestures — tap, drag, hold, and swipe. The multiple-touch ones, pinch and rotate, depend on multi-touch hardware such as iOS or Android devices. The C++ recognition framework underneath is open for you to extend with recognizers of your own.

![[Enable the Gestures gem to detect common gesture input actions.]]

To enable the Gestures gem for your project, see [Add modular features and assets with Gems](gems-system-gems.md).

**Topics**
+ [Configuring Gesture Recognizers](#configuring-gesture-recognizers)
+ [Responding to Gesture Input](#responding-to-gesture-input)

### Configuring Gesture Recognizers

Recognizers can be set up through C++ together with the **Gestures** system component over in the **System Entity Editor**. For more information, see [Configuring Advanced Settings](configurator-advanced.md).

**To configure gesture recognizers**

1. Inside the Project Configurator, choose **Advanced Settings**.

1. Within the **System Entity Editor**, choose **Add Component**, then open up **Gestures**.

1. Set whatever values you like on each recognizer. To raise the **Min Clicks or Taps** for a double-press gesture, say, just enter a new figure.
![[Use the System Entity Editor to manage the gesture settings.]]
**Note**
Hover over a recognizer to surface its description along with the values it accepts.

1. Once your edits are in, choose **Save**.

### Responding to Gesture Input

For every recognizer the **Gestures** system component surfaces, there's a matching gesture input channel sitting on a gesture input device.

Those gesture input channels behave like any other input channel from C++, Lua, or Script Canvas. Binding them to gameplay actions is done through an **Input** component, which comes out of the [Input Management Framework](gems-system-gem-input.md) and [Starting Point Input](gems-system-starting-point-input.md) gems.

To add input to an entity, see the **[Input](component-input.md)** component.

**Example Lua Script**
Below, a script waits for the default double-press gesture and reacts to it.

```
function GestureExample:OnActivate()
    self.inputChannelNotificationBus = InputChannelNotificationBus.Connect(self);
end

function GestureExample:OnInputChannelEvent(inputChannel)
    if (inputChannel.channelName == InputDeviceGestures.gesture_double_press) then
        -- Respond to the default double press gesture
    end
end

function GestureExample:OnDeactivate()
    if (self.inputChannelNotificationBus) then
        self.inputChannelNotificationBus:Disconnect();
    end
end
```

For more information, see [Input in Amazon Lumberyard](input-intro.md).

## Input Management Framework Gem

### Input Management Framework Gem

****

| --- |
|  Shipping as a [preview] release, the Input Management Framework Gem may still change.  |

For handling cross-platform game input — keyboard, controller, touch — within Lumberyard's component entity system, the Input Management Framework gem gives you a framework to do it.

![[Enable the Input Management Framework gem for the Input component.]]

It pairs with the [Starting Point Input](gems-system-starting-point-input.md) gem, which delivers the already-processed raw input. From there the Input Management Framework gem turns that raw input into user-defined gameplay events by way of the **[Input](component-input.md)** component.

For an example, see [Working with the Input Component](working-with-the-input-component.md).

For more information, see [Input in Amazon Lumberyard](input-intro.md).
