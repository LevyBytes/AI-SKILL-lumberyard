# Console In Depth, Waf Project Settings

> Lumberyard Audio (Wwise, ATL) reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Console in Depth; Waf Project Settings.

## Console in Depth

### Console in Depth

The console is the user-interface system that processes console commands and console variables. It also prints log messages and keeps a history of input and output.

### Color coding

Color coding in the game console works through the color indices 0..9 prefixed by a `$` character. The code itself stays hidden in the text the console prints. Plain log messages routed through the `ILog` interface can push text to the console.

```
This is normal $1one$2two$3three and so on
```

Above, one shows up red, two green, and three (along with everything after it) blue.

### Console Variables

Console variables offer an easy way to surface variables the user can change without hassle — either typed into the console at runtime or supplied as a command-line argument before the application starts.

The [Command Line Arguments] article covers how to work with command-line arguments in more detail.

In the code base, console variables usually go by `CVar`.

### Registering new console variables

For an integer- or float-based console variable, expose a C++ variable as a console variable using the `IConsole::Register()` function.

To declare a new string console variable, call the `IConsole::RegisterString()` function.

### Accessing console variables from C++

The `ICVar` interface exposes console variables. Fetch that interface with the `IConsole::GetCVar()` function.

The fastest way to read a console variable's value is to go straight to the C++ variable bound to the console variable proxy.

### Adding New Console Commands

Extending the console with new console commands is straightforward. Implement a new console command in C++ as a static function matching the `ConsoleCommandFunc` type. The `IConsoleCmdArgs` interface delivers this console command's arguments.

The code below sketches the skeleton of a console command:

```
static void RequestLoadMod(IConsoleCmdArgs* pCmdArgs);

void RequestLoadMod(IConsoleCmdArgs* pCmdArgs)
{
  if (pCmdArgs->GetArgCount() == 2)
  {
	 const char* pName = pCmdArgs->GetArg(1);
	 // ...
  }
  else
  {
	 CryLog("Error, correct syntax is: g_loadMod modname");
  }
}
```

This code registers the command with the console system:

```
IConsole* pConsole = gEnv->pSystem->GetIConsole();
pConsole->AddCommand("g_loadMod", RequestLoadMod);
```

### Console Variable Groups

Console variable groups give you a handy way to push predefined settings across several console variables in one shot.

In the code base, these usually go by `CVarGroup`. A console variable group can change other console variables, letting you assemble larger hierarchies.

**Warning**
Cycles in the assignments go undetected and may crash.

### Registering a new variable group

Register a new variable group by adding a fresh `.cfg` text file to the `GameSDK\config\CVarGroups` directory.

`sys_spec_Particles.cfg`

```
[default]
; default of this CVarGroup
= 4
e_particles_lod=1
e_particles_max_emitter_draw_screen=64

[1]
e_particles_lod=0.75
e_particles_max_emitter_draw_screen=1

[2]
e_particles_max_emitter_draw_screen=4

[3]
e_particles_max_emitter_draw_screen=16
```

This builds a new console variable group called `sys_spec_Particles` that acts like an integer console variable. Its default state is `4` (set on the line after the comment in the example).

Changing the variable applies the new state. Console variables absent from the `.cfg` file go unset. Every console variable must appear in the default section; breaking this rule prints an error message.

When a console variable isn't listed in a custom section, the value from the default section applies.

### Console variable group documentation

Documentation for the console variable group is produced automatically.

`sys_spec_Particles`

```
Console variable group to apply settings to multiple variables

sys_spec_Particles [1/2/3/4/x]:
 ... e_particles_lod = 0.75/1/1/1/1
 ... e_particles_max_screen_fill = 16/32/64/128/128
 ... e_particles_object_collisions = 0/1/1/1/1
 ... e_particles_quality = 1/2/3/4/4
 ... e_water_ocean_soft_particles = 0/1/1/1/1
 ... r_UseSoftParticles = 0/1/1/1/1
```

### Checking if a console variable group value represents the state of the variables it controls

#### From the console

From the console, type the console variable group name and press tab. When the variable value isn't represented, the console prints the value of `RealState`.

```
sys_spec_Particles=2 [REQUIRE_NET_SYNC] RealState=3
sys_spec_Sound=1 [REQUIRE_NET_SYNC] RealState=CUSTOM
sys_spec_Texture=1 [REQUIRE_NET_SYNC]
```

Run the console command `sys_RestoreSpec` to find out why the `sys_spec_` variables aren't representing the correct states.

#### From C++ code

From code, call the `GetRealIVal()` member function and compare what it returns against the result of `GetIVal()` on `ICVar`.

### Deferred execution of command line console commands

Commands passed through the command line with the `+` prefix land in a separate list, apart from the other console commands.

That list lets the application spread the execution of those commands across several frames instead of running them all in one go.

### Example

Take the following example.

```
--- autotest.cfg --
hud_startPaused = "0"
wait_frames 100
screenshot autotestFrames
wait_seconds 5.0
screenshot autotestTime

-- console --
StarterGameLauncher.exe -devmode +map SinglePlayer +exec autotest +quit
```

Here, the operations carried out were:
+ Load the SinglePlayer map.
+ Wait 100 frames.
+ Capture a screenshot named autotestFrames.
+ Wait 5 seconds.
+ Capture a screenshot named autotestTime.
+ Quit the application.

### Details

Commands fall into two categories: blocker and normal.

Each frame, the deferred command list is worked through as a fifo. The list keeps consuming elements for as long as it meets normal commands.

Once a blocker is pulled from the list and run, the process holds until the next frame. For example, `map` and `screenshot` are blockers.

A console command (either a command or a variable) can be flagged as a blocker at declaration time with the `VF_BLOCKFRAME` flag.

These synchronization commands are available.

**Optional Title**

| Command | Type | Description |
| --- | --- | --- |
| wait_frames num: | <int> | Hold for *num* frames before list execution continues. |
| wait_seconds sec: | <float> | Hold for *sec* seconds before list execution continues. |

## Waf Project Settings

### Waf Project Settings

As you set up a project's build settings (wscript), the build modules accept a number of distinct project settings that let you dial in the right parameters for the project.

Valid attributes for the various build modules appear in the table that follows.

**Build attributes**

| Attribute | Description | Target to Platform or Configuration |
| --- | --- | --- |
| additional_manifests | Extra manifests to attach to MSVC applications | Y |
| additional_settings | A container that bundles compile settings and applies them recursively; handy when you need per-file options inside a project. You could, for instance, switch off precompiled headers on one file like this:  ... additional_settings = Settings ( files = 'my_file.cpp', disable_pch=True ) | Y |
| build_in_dedicated | Defaults to True; set to False and the module is skipped when building under dedicated server mode | N |
| cflags | Extra C flags handed to the compiler | Y |
| cxxflags | Extra CXX flags handed to the compiler | Y |
| defines | Further pre-processor defines for the project, as a list | Y |
| enable_rtti | Turns RTTI on for a given module | Y |
| export_defines | Definitions, as a list, added to whichever module holds a 'use' dependency on this one | Y |
| export_definitions | Export definitions, as a list, exported by way of the /DEF: compiler option | Y |
| export_includes | Extra include paths, as a list, added to whichever module holds a 'use' dependency on this one | Y |
| features | Further custom features layered onto the project as it builds | Y |
| file_list | A list of file specs naming the files the project pulls in | Y |
| files | The files the module pulls in, as a list | N |
| force_dynamic_crt | Compels the project to use the dynamic runtime CRT | N |
| force_static_crt | Compels the project to use the static runtime CRT | N |
| framework | (Darwin) Names the framework to use | Y |
| frameworkpath | (Darwin) Extra paths to scan for frameworks | Y |
| includes | Extra include paths for the module | Y |
| lib | Extra input libraries to link against | Y |
| libpath | Extra library paths for the module | Y |
| linkflags | Extra linker flags handed to the linker | Y |
| meta_includes | Extra meta includes for WinRT, supplied through the /AI compiler option | Y |
| need_deploy | A hint to deploy the module ahead of debugging it in Visual Studio | N |
| output_sub_folder | An optional subfolder beneath the target output folder into which the module binary is copied | N |
| pch | Names the precompiled header (PCH) file when one is in use | N |
| platforms | The platforms the module is allowed to build on, as a list; leave it out and no specific platform is targeted at the project-definition level | N |
| priority_includes | Behaves like the includes paths, but this include list goes ahead of those set in the includes paths | N |
| source | Source files added straight to the project, as a list | N |
| target | The target's project name | N |
| use | A list of static-library modules within the Waf build that you can hang dependencies and static links onto | Y |
| uselib | Names a 3rd party library to add as a dependency | Y |
| vs_filter | The folder filter in the generated solution file under which this project sits | N |

### Platform and Configuration Targeting

Where it is permitted (check the third column in the table above), an attribute value can be made to apply only under specific target platforms and configurations. Any attribute can either hold for all builds or be narrowed to a particular platform/configuration pairing:
+ **[Attribute]** – Holds for the attribute across any target platform/configuration
+ **[target_platform]_[attribute]** – Holds for the attribute under any configuration on one specific target platform
+ **[configuration]_[attribute]** – Holds for the attribute under one specific configuration on any target platform
+ **[target_platform]_[configuration]_[attribute]** – Holds for the attribute on one specific target platform paired with one specific configuration

### Features

Custom features are something the Lumberyard Waf system lets you use to extend a project's build pipeline with extra functionality.

**Build features**

| Feature | Description |
| --- | --- |
| qt5 | Runs files through the QT5 moc processor |
| generate_rc_file | Produces an RC file and copies in resources like the icon file; win_x64 only |
| wwise | Wires up the environment, includes, libraries, and library paths so the build compiles and links with Wwise |
| GoogleMock | Wires up the environment, includes, libraries, and library paths so the build compiles and links with Google Mock |
| AWSNativeSDK | Wires up the environment, includes, libraries, and library paths so the build compiles and links with the AWS Native SDK library |
| AWSGameLift | Wires up the environment, includes, libraries, and library paths so the build compiles and links with the AWS GameLift library |
| GridMate | Wires up the environment, includes, libraries, and library paths so the build compiles and links with the GridMate library |
