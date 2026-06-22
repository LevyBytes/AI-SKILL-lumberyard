# Gems Available In Lumberyard, Gem Structure, Twitch Chat Gem, Order Independent Transparency

> Lumberyard Animation (CGA, CAF, CHRPARAMS, Geppetto) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Gems Available in Lumberyard; Gem Structure; Twitch Chat Gem; Order\-Independent Transparency.

## Gems Available in Lumberyard

### Gems Available in Lumberyard

These are the Gems that come with Lumberyard and are ready for you to enable:

**Topics**
+ [Asset Memory Analyzer Gem](asset-memory-analyzer-gem.md)
+ [Camera Framework Gem](gems-system-gem-camera.md)
+ [ChatPlay Gem](gems-system-gem-chatplay.md)
+ [Cloud Canvas Cloud Gems](gems-system-gem-aws-cloud-gems.md)
+ [Cloud Canvas Gem](gems-system-gem-aws.md)
+ [CryEntity Removal Gem](gems-system-cryentity-removal-gem.md)
+ [EMotion FX Animation Gem](gems-system-gem-emotionfx-animation.md)
+ [Fast Noise Gem](gems-system-gem-fast-noise.md)
+ [GameEffect Gem](gems-system-gem-game-effect.md)
+ [GameLift Gem](gems-system-gem-gamelift.md)
+ [GameState Gem](gems-system-gem-game-state.md)
+ [GameState Samples Gem](gems-system-gem-game-state-samples.md)
+ [Gestures Gem](gems-system-gem-gestures.md)
+ [Graphics Scripting](gems-system-gem-graphics-scripting.md)
+ [HMD Framework Gem](gems-system-gem-hmd.md)
+ [HttpRequestor Gem](http-requestor-gem.md)
+ [Image Processing](gems-system-gem-image-processing.md)
+ [In-App Purchases Gem](gems-system-gem-inapp-purchases.md)
+ [Input Management Framework Gem](gems-system-gem-input.md)
+ [Landscape Canvas Gem](gem-landscape-canvas.md)
+ [Lightning Arc Gem](gems-system-gem-lightning-arc.md)
+ [Legacy Terrain Gem](gems-system-gem-legacy-terrain.md)
+ [LmbrCentral Gem](gems-system-gem-lmbr-central.md)
+ [LyShine](gems-system-gem-lyshine.md)
+ [Maestro Gem](gems-system-gem-maestro.md)
+ [Metastream Gem](gems-system-gem-metastream.md)
+ [Microphone Gem](gems-system-gem-microphone.md)
+ [Multiplayer Gem](gems-system-gem-multiplayer.md)
+ [NullVR Gem](gems-system-gem-nullvr.md)
+ [NVIDIA Blast gem](nvidia-blast.md)
+ [NVIDIA Cloth gem](nvidia-cloth.md)
+ [Physically Based Shaders (PBS) Gem](gems-system-gem-pbs.md)
+ [PhysX](gems-system-gem-physx.md)
+ [PhysX Characters](gems-system-gem-physx-characters.md)
+ [PhysX Debug](gems-system-gem-physx-debug.md)
+ [Physics Entities Gem](gems-system-gem-physics.md)
+ [Primitive Assets Gem](gems-system-gem-primitive-assets.md)
+ [Process Life Management Gem](gems-system-gem-process-life-mgmt.md)
+ [Python Asset Builder gem](python-asset-builder.md)
+ [RAD Telemetry Gem](gems-system-gem-rad-telemetry.md)
+ [Rain Gem](gems-system-gem-rain.md)
+ [Render to Texture](gems-system-render-to-texture.md)
+ [SaveData Gem](gems-system-save-data.md)
+ [Scene Processing Gem](gems-system-gem-scene-processing.md)
+ [Script Canvas Gem](gems-system-gem-script-canvas.md)
+ [Scripted Entity Tweener Gem](gems-system-gem-scripted-tweener.md)
+ [Sky Clouds Gem](gems-system-gem-cloud.md)
+ [Slice Favorites](gems-system-gem-slice-favorites.md)
+ [Snow Gem](gems-system-gem-snow.md)
+ [Starting Point Input Gem](gems-system-starting-point-input.md)
+ [Twitch v5 Gem](gems-system-gem-twitch.md)
+ [Twitch API Gem](gem-twitch-api.md)
+ [Twitch Chat Gem](gem-twitch-chatplay.md)
+ [UiBasics Gem](gems-system-gem-uibasics.md)
+ [User Login Default Gem](gems-system-gem-user-login.md)
+ [Video Playback Gem](gems-system-gem-videoplayback.md)
+ [Video Playback Bink Gem](gems-system-gem-videoplayback-bink.md)
+ [Virtual Gamepad Gem](gems-system-gem-virtualgamepad.md)
+ [Virtual Reality Gems](gems-system-gem-virtualreality.md)
+ [Visibility](gems-system-gem-visibility.md)
+ [Websockets Gem](gem-websockets.md)
+ [White Box Gem](gem-white-box.md)

## Gem Structure

### Gem Structure

Any given gem package may hold the following:
+ Assets
+ A `gem.json` file
+ An icon file
+ Code

**To locate Lumberyard Gems**
+ Head to the `lumberyard_version\dev\Gems` directory. See [Gems Available in Lumberyard](gems-system-ref.md) for more.

**Topics**
+ [Gem Assets](#gem-assets-directory)
+ [Gem Icon File](#gem-icon-file)
+ [Gem JSON File](#gem-json-file)
+ [Gem Code](#gem-code-directory)
+ [Gem List File – gems.json](#gems-system-gem-list-file)
+ [Accessing Gems in Code](#accessing-gems-in-code)
+ [Gem Configuration Examples](gem-configuration-examples.md)

### Gem Assets

Every gem keeps an `Assets` directory holding its models, textures, scripts, and animations. You reach those asset files exactly the way you would in a game project, with Lumberyard treating this root directory as the base for locating asset paths. When it goes looking for `textures\rain\rainfall_ddn.tif`, for instance, it searches the `<GemName>\Assets\textures\rain\rainfall_ddn.tif` directory.

### Gem Icon File

A gem's icon is a `.jpg`, `.png`, or `.gif` file. The example below shows the icon belonging to the [Lightning Arc Gem](gems-system-gem-lightning-arc.md).

![[Icon file for the Lightning Arc gem.]]

### Gem JSON File

**Example**
The example file here holds the gem's metadata along with the properties that follow.

```
{
    "GemFormatVersion": 4,                                 // Required
    "Uuid": "e5f049ad7f534847a89c27b7339cf6a6",            // Required
    "Name": "ExampleGem",                                  // Required
    "DisplayName": "Environment Gem",                      // Optional, defaults to the [Name] field
    "Summary": "Gem description.",                         // Optional, defaults to ""
    "Tags": [                                              // Optional, defaults to []
        "Weather",
        "Weather Effects",
        "Sky"
    ],
    "EditorTargets": ["RainEditorPlugin"],                // Optional, defaults to [ ]
    "LumberyardVersion": ["==1.11.0.0"],                  // Optional
    "Version": "1.0.0",                                   // Required
    "IconPath": "path\preview.png",                       // Optional, defaults to ""
    "Modules": [                                          // Optional
        {
            "Type": "ModuleType",                         // Required
            "Name": "ModuleName",                         // Required
            "Extends": "GameModule"                       // Optional
        }

],
    "Dependencies": [                                     // Optional, defaults to []
        {
            "Uuid": "d378b5a7b47747d0a7aa741945df58f3",   // Required
            "VersionConstraints": ["~>1.0"],              // Required, must not be empty
            "_comment": "other_gem_name"                  // Optional, useful comment
        }
    ]
}
```

**GemFormatVersion**
A version number marking how the gem is built (its folder structure and semantics) and which Lumberyard versions it works with. Creating a gem in the Project Configurator sets this number for you automatically.
+ Lumberyard 1.11 and later – Gems have a default value of `4` for the `GemFormatVersion` field.
+ Lumberyard 1.5 to 1.10 – Gems have a default value of `3` for the `GemFormatVersion` field. The gems that are included with Lumberyard are AZ modules.
+ Lumberyard 1.4 and earlier – Gems have a default value of `2` for the `GemFormatVersion` field.

**Uuid**
The unique ID for the gem.

**Name**
The gem's name.

**DisplayName**
The gem's friendly name as shown in the Project Configurator.

**Summary**
A brief description of the gem.

**Tags**
A list of tags characterizing the gem.

**EditorTargets**
A list of extra Waf targets to build — handy for targets declared in the `wscript`, such as editor plugins that ship alongside gems.

**LumberyardVersion**
Which Lumberyard version to target. The value may take either of these forms:
+ An array of strings (for example, `["~>1.2.345.6789", "~>1.1.1", ">= 1.0"]`).
+ A single constraint string (for example, `"==1.2.3"`).

For more examples of acceptable version specifiers, see the list under [Dependencies](#dependencies).

**Version**
The gem's API version, which should conform to the [Semantic Versioning] specification.

**IconPath**
The path from the gem directory to its display icon. That icon may be a `.jpg`, `.png`, or `.gif` file, and 160 x 90 px is the recommended size.

**Modules**
The code product the gem turns out. Every module entry can carry these fields:
+ **Type** – Type of module that is defined. See [Module Types](#gem-module-types).
+ **Name** – Name of the module. You use this name when you refer to the module, and in the module's output file name.
+ **Extends** – Module to use as a base. The value can be only `"GameModule"` and you can use this field only for the following module types:
  + `EditorModule`
  + `Builder`

If the module does not have a name, specify `"GameModule"`.

When unspecified, the module inherits the fields below from the parent module's build settings. Set any of them yourself and your value overrides the parent's:
  + `file_list`
  + `platforms`
  + `configurations`
  + `defines`
  + `includes`
  + `features`
  + `lib`
  + `libpath`
  + `use`
  + `uselib`

**Dependencies**  
The UUIDs and versions of the other gems this gem relies on. Every acceptable version specifier pairs an operator with a version number. Consider these examples:
[[See the AWS documentation website for more details]]

The fields that follow pertain to `GemFormatVersion` 3 and earlier:

**EditorModule**
Sets whether the gem turns out a module that Lumberyard Editor loads.

**LinkType**
Sets how other gems and game projects are meant to link against this gem:
+ `Static` – Does not produce a `.dll` file and does not link.
+ `Dynamic` – Produces a `.dll` file and links all dependent projects against the `.dll` file using an import library.
+ `NoCode` – Does not produce a `.dll` or `.lib` file. The gem contains assets but not code. You can add a gem with the `NoCode` value to a game project without rebuilding.

### Module Types

The module types and how each is defined follow below. For sample gems that define module types, see [Gem Configuration Examples](gem-configuration-examples.md).

**GameModule**
This is the most elementary module type — if you've used gems before, your gems turn one out by default. Lumberyard Setup Assistant and Lumberyard Editor are what load these.
If a gem holds more than one `GameModule` type, you may leave off the `Name` field for a single `GameModule`. That keeps the gem's product `.dll` file under the same name when you move up to `GemFormatVersion` 4.

**EditorModule**
Loaded by Lumberyard Editor. When an `EditorModule` extends a `GameModule`, Lumberyard Editor loads the `EditorModule` in place of the `GameModule`. This comes in useful when an `EditorModule` holds the same components as a `GameModule` plus their editor components.

**StaticLib**
A module type worth using when your gem carries helper code that links into every dependent of the gem, or when your gem offers only statically usable code. This `StaticLib` is linked against by every module in every gem that requires this one.

**Builder**
Used by Asset Processor when it builds assets. See [Creating a Custom Asset Builder](asset-builder-custom.md) for more.

### Gem Code

A gem's code lives in its `<GemName>\Code` directory, which holds the following:

**wscript **
The Waf build script the template generates. It carries every build configuration option — target name, include paths, required libs, defines, and so on — and usually needs no editing.
See [Wscript and Modules](#wscript-and-modules) for more.

**gemname.waf_files**
A JSON listing of every file folded into the game project. Its root object exposes a property per uber file plus a special `NoUberFile` object, and each child object holds a named array of files whose name is the filter applied in the generated projects. The gem template ships a default `.waf_files` list, and every new file you add to your game project belongs here.

**gemname_tests.waf_files**
A JSON listing of all of a gem's test files, formatted just like `gemname.waf_files`.

**Include/GemName**
A directory holding the headers that declare the gem's public API.
Other gems are allowed to include it. It shouldn't carry implementations or anything beyond virtual function definitions. The gem template supplies a default `GemNameBus.h` carrying a `GemNameRequestBus` interface that declares the public functionality.
For more, see [Working with the Event Bus (EBus) system](ebus-intro.md).

**Source**
A directory holding these generated files:
+ `StdAfx.h` – Includes frequently required files.
+ `StdAfx.cpp` – Includes the `StdAfx.h` file.
+ `GemNameSystemComponent.h` – Contains the definition of a system component that handles calls to `GemNameRequestBus`.
+ `GemNameSystemComponent.cpp` – Contains the implementation of the `GemNameSystemComponent` class.
+ `GemNameModule.cpp` – Contains the `AZ::Module` class definition, which is used to register components and do additional component reflection.
**Note**
This class can instead be made to extend `CryHooksModule` (in `IGem.h`) so that `gEnv` is attached for you.

**Tests **
A directory holding your gem's unit tests. Every file in it should be added to `gemname_tests.waf_files`.
`GemNameTest.cpp` – Contains an example for writing gtests for your gem, which are unit test files for your gem.

### Wscript and Modules

For a gem to build correctly, its `wscript` has to call `bld.DefineGem(...)`. The `DefineGem` function takes keyword arguments that map each module's name to a dictionary holding that module's build settings. When a module has no name, its build settings can go straight into the `DefineGem()` call itself.

Every module gets these default settings applied:
+ `target`: `gem_name_module_name`

If the module does not have a name, the default value is `gem_name`.
+ `file_list`: `gem_name_module_name.waf_files`

If the module does not have a name, the default value is `gem_name.waf_files`
+ `test file_list`: `gem_name_module_name_tests.waf_files`

If this file exists, it is automatically added to the `file_list` when building tests.
+ `vs_filter`: `"Gems"`
+ `output_file_name`: `Gem.gem_name.module_name.gem_uuid.gem_version`

If the module does not have a name, the default value is `Gem.gem_name.gem_uuid.gem_version`.
+ `platforms`: `all`

For `Builder` and `EditorModule` module types, the default value is: `['win', 'darwin']`.

For more information, see [Module Types](#gem-module-types).
**Note**
Overriding this value is not recommended.
+ `configurations`: `all`

For `Builder` and `EditorModule` module types, the default value is: `['debug_all', 'profile_all']`.
**Note**
Overriding this value is not recommended.
+ `includes`: `['Include', 'Source']`

This also contains the include path of all dependencies.
+ `pch`: 'StdAfx.cpp'
+ `use`: All modules that require linking from all dependencies.

For more on `waf` and `wscript` files, see [Using the Waf Build System](waf-intro.md).

### Gem List File – gems.json

Each project directory has its `gems.json` list file at the root. For the Samples Project, say, that `gems.json` sits in the `lumberyard_version\dev\SamplesProject` directory. The example file here enumerates every gem the game project uses.

**Example**

```
{
    "GemListFormatVersion": 2,                           // Required
    "Gems": [
        {
            "Path": "Gems/Rain",                         // Required
            "Uuid": "e5f049ad7f534847a89c27b7339cf6a6",  // Required
            "Version": "0.1.0",                          // Required
            "_comment": "Rain"                           // Optional, useful comment
        }
    ]
}
```

### Accessing Gems in Code

Reaching a gem from code looks like the example below:

```
>#include <GemName/GemNameBus.h>
//...
EBUS_EVENT(GemName::GemNameRequestBus, MyFunction, withArgs);
```

## Twitch Chat Gem

### Twitch Chat Gem

The Twitch Chat Gem hands you a flexible framework for crafting tailored game interactions between streamers and their spectators on Twitch — the world's foremost social video platform and gaming community. Bolt Twitch ChatPlay onto your project and connecting to Twitch IRC over WebSocket becomes quick and painless.

Twitch ChatPlay also handles chat commands, polls, and surveys that Twitch viewers can set off from the Twitch chat channel. You might, for example, wire up a `#cheer` chat command that kicks off celebration animations in your game.

### Gem Setup

Putting the Twitch Chat Gem to work in your project takes the following setup:

1. Add the **Twitch Chat API** Gem and the **Websockets** Gem to your project.

The Twitch Chat API Gem has a dependency on the Websockets Gem.

1. Set up the Twitch account the game will use. You'll supply your own username, or whatever username you want standing in for you (a bot id, perhaps, possibly carrying mod permissions in the channel, depending on what you're after).

1. Get a [Twitch OAuth token].
**Important**
Guard this token and **do not share** it publicly! It's effectively your connection password, and anyone you hand it to can impersonate your account.

For more on **Twitch IRC** and authentication, see the [Twitch documentation].

That's everything — the Gem is ready to use. For how to put Twitch ChatPlay to work in your game, see [Intro to ChatPlay](chatplay-intro.md) and [Using the Twitch Chat Gem](chatplay-using-twitch-chat-gem.md).

## Order\-Independent Transparency

### Order-Independent Transparency

Order-independent transparency (OIT) fixes how transparent objects render when they're drawn in the wrong order.

![OIT example animation for Amazon Lumberyard.]

OIT comes in handy when you build the following:
+ Concave geometry – With concave shapes like a tumbler, a wine glass, or a glass sculpture, some triangles end up covering the same pixels and stacking on one another. OIT clears up the out-of-order glitches that crop up at particular viewing angles.
+ Intersecting geometry – With intersecting shapes such as hair planes, triangles from separate draws can cross. OIT sorts the triangles correctly for every pixel.
+ Transparent objects inside transparent objects – Think liquids poured into glasses, holograms, or x-ray-style effects.

For further illustration, refer to the images that follow.

****

| --- |--- |--- |--- |
| Here OIT isn't required. Painting object 1, next object 2, and last object 3 turns out fine. | Here OIT is required. Painting object 1 followed by object 2 falls apart, since some of object 1's pixels belong ahead of object 2's pixels (and the reverse holds too). | Here OIT is required. Object 2 stretches out and its midpoint sits ahead of object 1, yet it has to render behind object 1. | Here OIT is required. Some portions of object 1 render behind others of the same object, and which one renders first isn't something you can dictate. |
|  ![Image NOT FOUND]  |  ![Image NOT FOUND]  |  ![Image NOT FOUND]  |  ![Image NOT FOUND]  |

### Configuring Order-Independent Transparency for Lumberyard

You set up OIT either through the console or by authoring a level configuration file that carries this setting.

Set `r_AlphaBlendLayerCount` to however many transparency layers you want OIT to resolve. A value of 1 takes care of most out-of-order transparency problems.

Valid values: 0 – 4

0 = Disables OIT
+ Specify the value for the `r_AlphaBlendLayerCount` console variable
+ Specify the value for the `level.cfg` file in the `lumberyard_version\dev\project_name\Levels\level_name` directory.

For more information, see [Configuring Console Variables](console-intro.md#configuring-console-variables-cvars).

OIT depends on the following:
+ Hardware requirements: DirectX 12_1 feature level compatible graphics card (NVIDIA Maxwell & Pascal, 4th generation Intel core processors).
+ Software requirements: DirectX 11.3 and 12 runtime on Windows 10 compiled with Windows 10 SDK.

**To set the Windows 10 SDK for Lumberyard**

1. Open `user_settings.options` in a text editor — you'll find it in the `lumberyard_version\dev\_WAF_` directory.

1. In the `[Windows Options]` section, set `win_vs2017_winkit` to whichever Windows 10 SDK version you have (for example, *10.1.17134.12*).

1. Build your game project. See [Building Lumberyard projects](game-build-intro.md) for more.
