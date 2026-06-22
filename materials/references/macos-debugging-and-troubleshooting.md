# Macos Debugging And Troubleshooting, Building Macos Games, Creating A Project For Your Macos Games, Running Macos Games ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: macOS Debugging and Troubleshooting; Building macOS Games; Creating a Project for Your macOS Games; Running macOS Games; Create macOS projects in Lumberyard; Building Shaders for macOS Games; Advanced Attribute; Collision Attribute; Adding particle effects.

## macOS Debugging and Troubleshooting

### macOS Debugging and Troubleshooting

This feature is in preview release and is subject to change.

Because Lumberyard ships with full source-code access, you can debug a macOS application in Xcode without any extra Lumberyard-specific procedure. For information about debugging and profiling your macOS application, see [Debugging] in the official Apple developer documentation.

**Unable to see activity in the shader compiler window**
Compiling, on demand, just the subset of shaders your game needs means connecting to the shader compiler running on your PC. You can check that your app connected properly and pulled every shader by watching the output in the shader compiler window. If that window still shows nothing, recheck your setup against the steps on the [Building Shaders for macOS Games](osx-shaders-building.md) page.

Cleaning the project does not create a full rebuild of the macOS application

A custom build step in Lumberyard produces the final executable plus temporary C++ object files, writing them to the `\BinTemp\darwin_x64_debug` or `\BinTemp\darwin_x64_profile` directory under your install location. Unlike an ordinary Xcode project, forcing a full rebuild of the macOS application means either manually clearing the output folder yourself or running one of these Waf commands from a Terminal window:
+ To build debug, run the following command: `lmbr_waf.sh clean_darwin_x64_debug`
+ To build profile, run the following command: `lmbr_waf.sh clean_darwin_x64_profile`
+ To build release, run the following command: `lmbr_waf.sh clean_darwin_x64_release`

**Observed frame rate varies greatly**
The frame rate you observe while running can shift with the build you launch (debug versus profile) and with whether the Xcode debugger is attached. To put the frame rate in the screen's upper-right corner, set the `r_DisplayInfo` configuration variable to **1** or above. Generated Xcode projects default their build scheme to debugging. To test or profile how fast your application runs, we suggest you [edit your active scheme] so it runs a profile build, and clear **Debug executable**.

## Building macOS Games

### Building macOS Games

This feature is in preview release and is subject to change.

Before a game will run on a macOS machine, make sure the shader compiler (located in the `lumberyard_version\dev\Tools\CrySCompileServer\x64\profile` directory) is up and running on your PC. For more information, see [Building Shaders for macOS Games](osx-shaders-building.md).

**To build your game for macOS**

1. On the Mac, open a Terminal window and go to the root of your Lumberyard installation (`lumberyard_version/dev`).

1. To create an Xcode project and ready the Lumberyard build system for your app, run the following command: `sh lmbr_waf.sh configure xcode_mac`
**Note**
Metal is the default renderer.

1. Build your game with one of these approaches:
   + Use a command line to build various targets of your game:
     + To build debug, run the following command: `sh lmbr_waf.sh build_darwin_x64_debug -p all`
     + To build profile, run the following command: `sh lmbr_waf.sh build_darwin_x64_profile -p all`
     + To build release, run the following command: `sh lmbr_waf.sh build_darwin_x64_release -p all`
   + Use Xcode and the generated solution located in the `Solutions` folder in the directory where you installed Lumberyard to build your game.

## Creating a Project for Your macOS Games

### Creating a Project for Your macOS Games

This feature is in preview release and is subject to change.

The topics under [Create macOS projects in Lumberyard](osx-intro.md) walk through the bundled Samples Project to show how Lumberyard builds game assets, shaders, and macOS applications. The very same instructions apply when you set up a project for your own macOS game.

**Note**
Confirm you have the prerequisites (see [Create macOS projects in Lumberyard](osx-intro.md)) and that your Mac is correctly configured to compile for macOS computers.

**To create a project for your macOS game**

1. On the PC, create a new project with the Project Configurator. For information, see [Creating Lumberyard projects](configurator-intro.md).

1. Commit the new project to your revision control system, then check it out onto your Mac.

1. Open the `user_settings.options` file (found in the `lumberyard_version\dev\_WAF_` directory) and set `enabled_game_projects` to the name of the project you just created:

```
   [Game Projects]
   enabled_game_projects = MyProject
   ```

To build several projects at once, separate the project names with commas:

```
   [Game Projects]
   enabled_game_projects = SamplesProject,MyProject,OtherProject
   ```

1. From a command line window, configure and build your project following the instructions on the [Building macOS Games](osx-game-building.md) and [Running macOS Games](osx-game-deploying.md) pages.
**Note**
With multiple projects enabled, you can switch among the targets inside your Xcode project.

## Running macOS Games

### Running macOS Games

This feature is in preview release and is subject to change.

Before a game will run on a macOS machine, make sure the shader compiler (located in the `lumberyard_version\dev\Tools\CrySCompileServer\x64\profile` directory) is up and running on your PC. For more information, see [Building Shaders for macOS Games](osx-shaders-building.md).

**To run your game on a macOS computer**

1. Open the Xcode solution you generated (found in the `Solutions` folder under the directory where you installed Lumberyard).

1. Build, run, and debug the application just as you would with any other Xcode project. For information, see [Launching Your Mac App].

1. (Optional) Load a different level by doing one of these:
   + Bring up the console window with the tilde (**~**) key, then type `map <name of map or level to load>`. The console offers tab completion, so pressing **Tab** after the map command lists the maps and levels you can load.
   + Edit your game's `autoexec.cfg` file so the `map` command points at a different map or level, then run the game from Xcode again.

For instance, with the Samples Project you would edit the `autoexec.cfg` file in the `/dev/SamplesProject` directory. On macOS the Advanced_RinLocomotion level is supported.

1. Move through your game with these controls:
   + Switch cameras with the buttons in the screen's lower right corner.
   + Move Rin in the Character Controller view using the mouse or keyboard (**WASD**).
   + Jump in the Character Controller view with the **Space** key.
![[Image NOT FOUND]]

## Create macOS projects in Lumberyard

### Create macOS projects in Lumberyard

This feature is in preview release and is subject to change.

Lumberyard can build macOS applications. It bundles four macOS-supported sample projects you can study to learn how to build macOS game assets with the Asset Processor, compile shaders through the remote shader compiler, and build and deploy macOS applications using the Lumberyard build tools.

**Topics**
+ [Prerequisites](#osx-prerequisites)
+ [Setting Up Your Mac](#osx-setting-up)
+ [Building macOS Games](osx-game-building.md)
+ [Building Game Assets for macOS Games](osx-assets-building.md)
+ [Building Shaders for macOS Games](osx-shaders-building.md)
+ [Running macOS Games](osx-game-deploying.md)
+ [macOS Debugging and Troubleshooting](osx-debugging-troubleshooting.md)
+ [Creating a Project for Your macOS Games](osx-game-creating.md)

### Prerequisites

To build for macOS or iOS, Lumberyard needs the following present on your Mac:
+ [Lumberyard Mac Support Files]
+ [Xcode 11] or later
+ macOS Mojave or later

**Note**
Editing levels in Lumberyard Editor requires Windows 10. You need access to a PC running Lumberyard, plus the ability to move around and run commands from Terminal on your Mac.

### Setting Up Your Mac

Once Lumberyard is downloaded and extracted on your Mac, run Lumberyard Setup Assistant to install the third-party software needed to run the game and compile the game code, engine, and asset pipeline.

**To run Lumberyard Setup Assistant**

1. Go to the directory where you extracted Lumberyard, navigate into the `/dev/Tools/LmbrSetup/Mac` directory, and run `SetupAssistant`.

1. Confirm that the engine root path is right.

1. On the **Get started** page, choose the following and then click **Next**:
   + **Run your game project**
   + **Compile the game code**
   + **Compile the engine and asset pipeline**
   + **Compile the Lumberyard Editor and tools**
**Note**
macOS does not support Lumberyard Editor. Picking this option only enables building the asset processor and resource compiler.
   + **Compile for iOS devices**
   + (Optional) **Compile for Android devices**
**Note**
Choose this option when you are targeting Android devices. Doing so requires the Android SDK to be installed on your Mac.

1. Work through the onscreen instructions to finish installing whatever third-party software or SDKs you need. For more information about using Lumberyard Setup Assistant, see [Using Lumberyard Setup Assistant to Set Up Your Development Environment](lumberyard-launcher-intro.md).

1. Open a command line window and go to your Lumberyard `dev` directory.

1. To set up the build system, run the following command: `sh lmbr_waf.sh configure`

1. From the Finder, open the `user_settings.options` file (found in the `/lumberyard/dev/_WAF_/` directory).

1. Confirm **enabled_game_projects** points at your game project — SamplesProject, for example. If **enabled_game_projects** is wrong, fix and save the `user_settings.options` file, then rerun the `configure` command (`sh lmbr_waf.sh configure`).

## Building Shaders for macOS Games

### Building Shaders for macOS Games

This feature is in preview release and is subject to change.

To reach high-quality, realistic graphics, Lumberyard relies on a flexible shader system. Since shader compilation hinges on the Windows-only HLSL optimizer, you have to connect to a shader compiler on your PC whenever you run a game on macOS during development. That compiles, on demand, the subset of shaders your game requires.

**Note**
Put your PC and macOS computer on the same network, and open any firewalls so traffic can pass through port 61453.

When a fresh shader needs compiling, the game pauses while the binary shader permutation builds on your PC and is returned to your macOS computer. After that round trip, the shader is cached locally. At release time, you have to pack and ship every cached binary shader.

An allow list lets you name the IP addresses permitted to reach your remote shader compiler. For information, see [Creating an allow list for the Remote Shader Compiler](mat-shaders-custom-dev-remote-compiler.md#mat-shaders-custom-dev-remote-compiler-allow).

**To build the shader compiler (if not already done)**

1. On the PC, open a command line window and go to the `lumberyard_version\dev` directory.

1. Type the build command matching your Visual Studio version:

```
   lmbr_waf build_win_x64_vs2017_profile -p all --targets=CrySCompileServer
   ```

**To run the shader compiler on your PC**

1. Go to the `lumberyard_version\dev` directory.

1. Open the `system_osx_osx_gx.cfg` file and change the **localhost** entry for `r_ShaderCompilerServer` to the IP address of the PC that will host the shader compiler.

1. Start Asset Processor if it isn't already running.

1. Confirm the `cache` folder is shared between your PC and Mac by inspecting the matching cache file (found in the `lumberyard_version\dev\cache\SamplesProject\ios\system_osx_osx_gx.cfg` directory).

## Advanced Attribute

### Advanced Attribute

The **Advanced** attribute is where you set advanced appearance and optimization options.

**Advanced Attribute Parameters**

| Name | Description |
| --- | --- |
| Force Generation | (CPU only) Adds a force produced by the emitter. |
| Fill Rate Cost | (CPU only) Scales how much the emitter adds to the overall fill rate. This influences the automatic culling of large particles once the global limit is hit. Use a value above 1 when the effect is comparatively costly or unimportant. Use a value at or below 0 when the effect is important; you shouldn't then run into automatic culling. Valid values: `0`+Default value: `1` |
| Heat Scale | (CPU only) Scales thermal vision. Valid values: `0` to `4`Default value: `0` |
| Sort Quality | (CPU only) Provides more precise sorting of new particles within the emitter's list. To prevent the popping caused by reordering the render particle order, particles are never re-sorted once emitted. Instead, sorting happens only at emission time, relative to the main camera's position. Valid values: `0` to `2`Default value: `0` |
| Half Res | Draws particles through a separate pass at half resolution, trimming rendering cost. Enable it by setting the `r_ParticlesHalfRes` console variable to `1`. For details, see Using the Console Window. Default value: false |
| Streamable | (CPU only) Lets texture or geometry assets stream from storage normally. Default value: true |
| Particle Size Discard | (GPU only) Drops particles smaller than the set screen-space pixel size. Valid values: `0` to `255`Default value: `0` |
| Depth of Field Blur | (GPU only) Blurs particles against depth-of-field full-screen effects. Geometry and decal types are left out. Default value: false |
| Spherical Volume | (CPU only) Mimics adding spherical volume to the particle, scaling particle size to set the volume. Default value: `1` |

## Collision Attribute

### Collision Attribute

The **Collision** attribute is where you set how the particle's physics behavior is controlled.

**CPU Collision Attribute Parameters**

| Name | Description |
| --- | --- |
| Physics Type | Sets how the particle behaves physically. |
| Collide Terrain | Brings terrain into particle collisions. Default value: false |
| Collide Static Objects | Brings non-terrain, static objects into particle collisions. This carries a cost. Default value: false |
| Collide Dynamic Objects | Brings non-terrain, dynamic objects into particle collisions. This carries a cost. Default value: false |
| On Collide | The particle dies once it strikes the static environment. Default value: **Die** |
| Max Collision Events | Caps how many collisions the particle is allowed during its physics simulation. It applies only to particles whose Physics Type is Rigid Body. Valid values: `0` to `255`Default value: `0` |
| Bounciness | Drives the elasticity of the collision response. It applies only to particles whose Physics Type is Simple Collision. You can override it by setting Surface Type, and a special value of –1 makes the particle die on its first collision. Valid values: anyDefault value: `0` |
| Collision Fraction | Sets what fraction of the emitted particles actually run collisions. Valid values: `0` to `1`Default value: `1` |
| Collision Cutoff Distance | Sets the farthest distance from the camera at which collisions still run. A value of 0 means infinite. Valid values: `0+`Default value: `0` |
| Surface Type | Picks among a range of surface material types to drive the collision behavior. When set, Surface Type overrides Bounciness and Dynamic Friction. Default value: none |
| Dynamic Friction | The dynamic friction coefficient. When set, Surface Type overrides Dynamic Friction. It applies only to particles whose Physics Type is Simple Collision. Valid values: `0+`Default value: `1` |
| Thickness | Sets what fraction of the particle's visible radius serves as the physical radius. It applies to particles whose Physics Type is Simple Physics and to geometry particles whose Physics Type is Simple Collision. Valid values: `0+`Default value: `1` |
| Density | Sets the particle density in kg/m^3. A physically accurate example value is Water = 1000. It applies only to particles whose Physics Type is Simple Physics or Rigid Body. Valid values: `0+`Default value: `1000` |

**GPU Collision Attribute Parameters**

| Name | Description |
| --- | --- |
| Depth Collision | Sets how the particle behaves physically. |
| Cubemap Far Plane | Sets the far plane distance used for cubemap depth buffer generation. Default value: `20` |
| Die on Collide | The particle dies once it strikes the static environment. Default value: **Die** |
| Bounciness | Drives the elasticity of the collision response. It applies only to particles whose Physics Type is Simple Collision. You can override it by setting Surface Type, and a special value of –1 makes the particle die on its first collision.Valid values: anyDefault value: `0` |
| Thickness | Sets what fraction of the particle's visible radius serves as the physical radius. It applies only to particles whose Physics Type is Simple Physics.Valid values: `0+`Default value: `1` |

## Adding particle effects

### Adding particle effects

Lumberyard ships with an advanced particle effects system you can use to fake explosions, fire, smoke, sparks, water spray, fog, snow, rain, and more. Use the **Particle Editor** to build and manage particle effects in your game. You can drop particle emitters into your level, attach them to an object, set up a material for a custom effect, and steer these effects from **Script Canvas** and the Track View.

Lumberyard renders particles through two shaders:
+ Particles Shader – Renders particle effects that respond to light. These can throw shadows and produce reflections.
+ ParticleImposter Shader – Renders mesh particle effects that don't respond to light. These throw no shadows and produce no reflections.

**Topics**
+ Using the Particle Editor
+ Particle Effects Best Practices
+ Advanced Particle Techniques
+ Particle Debugging with Console Variables
