# Adding A Build Module, Adding 3D Cloud Shadows, Setting Cloud Shading Parameters, Adding Weather Effects ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Adding a Build Module; Adding 3D Cloud Shadows; Setting Cloud Shading Parameters; Adding Weather Effects; Adding Global Wind; Adding Wind Effects.

## Adding a Build Module

### Adding a Build Module

The Lumberyard Waf build system lets you author a custom build module. Predefined build modules give you a way to bring any plugin or shared library into the engine SDK for Lumberyard.

Out of the box, the Waf system supplies modules and methods that translate assorted keywords into Waf commands for building applications and shared and static libraries, and that also act as a project container for files. The `cryengine_modules.py` file holds functions that wrap those modules with extra keywords and logic, extending stock Waf into a system tailored to Lumberyard's needs. Beyond the standard Waf build capabilities, the functions across these modules add support for precompiled headers (`pch`), content file support (`.waf_files`), monolithic builds, uber files, and Microsoft Visual Studio (msvs) generation.

Building a module involves these steps:

1. Create the source folder and script

1. Create a basic wscript module

1. Create the `.waf_files` content file

1. Specify additional include paths and external library linking

1. Add a project dependency

### Creating a New Module

The Lumberyard Waf build system accepts the following module types, which you can create and add:

****

| Build Module | Description | Project Type |
| --- | --- | --- |
| CryEngineModule | Modules the Lumberyard engine module system loads dynamically while running. For Performance and Release configurations, each project built from one of these is rolled monolithically into the final output. Should the libraries go unlinked, these modules' source is compiled in instead. For Debug and Profile configurations, they instead build as shared libraries. Versioning data is injected on Windows according to the root-folder waf_branch_spec.py file, which is why the waf_files content must carry a Windows resource (`.rc`) file. | Shared Library (Non-Release), Static Library Performance (Performance, Release) |
| CryEngineSharedLibrary | Declares a shared library any other module in Waf may use. Provided they share the dependent project's directory path, such modules attach as a dependency to others via the use keyword. | Shared Library |
| CryEngineStaticLibrary | Declares a static library any other module in Waf may use. Provided they share the dependent project's folder path, such modules attach as a dependency to others via the use keyword. | Static Library |
| CryLauncher | Declares the build definition for launchers, with one created per game project across each supported platform. Whichever launchers the current platform can generate live in the \Code\Launcher subfolder. Bringing in another platform adds a fresh launcher project there built on the CryLauncher module. | Executable |
| CryDedicatedServer | Behaves much like CryLauncher, only it serves dedicated server projects. | Executable |
| CryConsoleApplication | Builds console applications. Under Windows it yields a console application in place of a Windows application. | Executable |
| CryBuildUtility | Declares build utility projects, AZCodeGenerator among them. Such utilities land in a build_utilities group run before the standard build group. | Executable |
| CryFileContainer | Establishes a file container for projects. | None |
| CryEditor | Used by Lumberyard Editor projects. | Executable |
| LumberyardApp |  |  |
| CryEditorUiQt | Used by the CryEditor`UI_QT` plugin. |  |
| CryPlugin | Used by Lumberyard Editor plugin projects. It drops into the \EditorPlugins subfolder on its own and Lumberyard Editor loads it automatically at runtime. | Shared Library |
| CryStandAlonePlugin | Used by Lumberyard Editor plugin projects. Where it differs from CryPlugin: it imports neither SANDBOX nor `EDITOR_COMMON`, enables RTTI, and points nodefaultlib:/ at libcmt. | Shared Library |
| CryPluginModule | Declares shared libraries a Lumberyard Editor plugin can use. When a plugin needs to link to a Cryengine plugin module, it leans on Waf's use feature. | Shared Library |
| CryResourceCompiler | Used by the Resource Compiler, which implicitly names the target rc and places the subfolder at \rc beneath the \configure output folder. | Executable |
| CryResourceCompilerModule | Used by the Resource Compiler, which implicitly names the target rc and places the subfolder at rc beneath the \configure output folder. | Shared Library |
| CryPipelineModule | Declares pipeline modules, such as the ones for the 3ds Max and Maya exporters. | Custom |
| CryQtApplication | Declares Qt 5 applications Lumberyard Editor can start, the Asset Processor for instance. | Executable |
| CryQtConsoleApplication | Declares Qt 5 console applications Lumberyard Editor can start, such as the Asset Processor batch file. | Executable |

The example in this topic walks through creating a CryEngineModule.

### Build Module Keywords

What follows are the general keywords the build modules accept. The targetable keywords listed can be narrowed to a particular platform or configuration. On its own a keyword applies across every supported platform and configuration, but to make a keyword platform- or configuration-specific you must embed the platform or configuration name within it.

A few more things to keep in mind:
+ For values that combine platform and configuration, the general form is *<platform>_<configuration>_<keyword>*.
+ For platform-specific values, the general form is *<platform>_<keyword>*
+ For configuration-specific values, the general form is *<configuration>_<keyword>*

To cut down on repetition in `wscript` files, you can use the following keyword macros:

***<platform>*_ndebug_*<keyword>***
This macro spares you from repeatedly listing certain non-debug flags. Lumberyard has a single debug configuration and three non-debug ones.

****

| Keyword | Description | Targetable? |
| --- | --- | --- |
| target | The target project's name. |  |
| platforms | Which platforms this module is limited to. Leave it out and it defaults to all, meaning every supported target platform on the current host. | No |
| configurations | Which configurations this module is limited to. Leave it out and it defaults to all. Beyond the usual configurations (debug, profile, and release), a configuration can be tied to one platform by prefixing the configuration with the platform name and a colon. So a module supporting only debug and profile on iOS would list `ios:debug` and `ios:profile`. |  |
| file_list | The .waf_files JSON file holding the project's file list definition. | Yes |
| pch | The precompiled header's name. Supplying it switches precompiled headers on. |  |
| use | Extra projects to bring in as a use dependency. | Yes |
| uselib | Extra libraries to draw on. | Yes |
| defines | Extra preprocessor defines for the project. | Yes |
| includes | Extra include paths. | Yes |
| cflags | Extra C flags. | Yes |
| cxxflags | Extra C++ flags. | Yes |
| lib | Extra libraries to link against. | Yes |
| libpath | An extra library include path. | Yes |
| stlib | A boolean that marks the module as a static library. | Yes |
| stlibpath | The lib path for static libs (usually identical to any lib). | Yes |
| linkflags | Extra link flags applied during the linker phase. | Yes |
| export_definitions | The export definition filename (.def file). | Yes |
| features | Any extra features to tag onto this project. | Yes |
| output_file_name | An output file name that overrides the target-based default output file. | Yes |
| framework | Extra frameworks (Darwin). | No |
| frameworkpath | Extra framework paths (darwin). | No |
| export_defines | Extra preprocessor defines passed along to any module that takes the current module as a project dependency. | No |
| export_includes | Extra library include paths passed along to any module that takes the current module as a project dependency. | No |
| additional_settings | Extra settings applied to specific files. | Yes |
| meta_includes | Meta includes for WinRT. | Yes |
| files | An alternate route for passing files into a build project for processing. | Yes |
| winres_includes | Extra include paths for the winres compiler. | No |
| winres_defines | Extra defines for the winres compiler. | No |
| enable_rtti | A flag that turns on rtti settings for a project. | Yes |
| rpath | Extra relative library paths (Darwin). | No |

### Creating a Basic Wscript Module

In the wscript file you declare the module name (`target`), the `.waf_files` content file (`file_list`), the Visual Studio filter (`vs_filter`), and the precompiled headers (`pch`).

Create a wscript module with the following:

```
def build(bld):

bld.CryEngineModule(
        target      = 'MyEngineModule',
        vs_filter   = 'LyEngine',
        file_list   = 'myenginemodule.waf_files',
        pch         = 'StdAfx.cpp'
    )
```

For the Lumberyard Waf build system to discover the new folder and script, that folder has to be added to the list of subfolders that get recursed. Because this project goes under `lumberyard_version/Code/CryEngine/MyEngineModule`, the wscript in the parent `lumberyard_version/Code/CryEngine` folder needs updating.

Update the wscript located in the `lumberyard_version/Code/CryEngine` folder with the following:

```
SUBFOLDERS = [
        'CryInput',
        'Cry3DEngine',
        ...
        'MyEngineModule',
    ]

def build(bld):
    # Recursive into all sub projects
    bld.recurse(SUBFOLDERS)
```

### Creating the .waf_files Content File

The example wscript named a file called `myenginemodule.waf_files` as the project content file. That project content file can take any of these forms:
+ One file that declares the project's source files
+ Several files that together declare the project's source files
+ Platform/configuration, where some files apply to just one platform (console-specific files, say)

The `myenginemodule.waf_files` example below shows a simple module made up of six files:

```
{
    "NoUberFile":
    {
        "Root":
        [
            "StdAfx.cpp",
            "StdAfx.h"
        ]
    },
    "myenginemodule_uber_0.cpp":
    {
        "Root":
        [
            "myenginecore.cpp",
            "myenginecore.h",
            "myengineextras.cpp",
            "myengineextras.h"
        ]
    }
}
```

### Specifying Additional Include Paths and External Library Linking

To wire the module up to external modules, update the wscript so it specifies the include path and the related project setting flags for linking, such as includes, lib, libpath, and linkflags.

In this example, you add the following to your module:

1. Google mock libraries for Win x64

1. Preprocessor DEFINE called `USE_GMOCK` to inject into the compile based on the platform Win x64

1. Link-time code generation flag to enable instrumentation (`/LTCG:PGOPTIMIZE`)

Add the following to your wscript module:

```
def build(bld):

bld.CryEngineModule(
        target          = 'MyEngineModule',
        vs_filter       = 'LyEngine',
        file_list       = 'myenginemodule.waf_files',
        pch             = 'StdAfx.cpp',

win_includes    = [Path('Code/SDKs/GoogleMock/include')],
        win_lib         = ['gmock'],
        win_linkflags   = ['/LTCG:PGOPTIMIZE'],
        win_defines     = ['USE_GMOCK'],
        win_x64_debug_libpath       = [Path('Code/SDKs/GoogleMock/bin/x64/Debug')],
        win_x64_profile_libpath     = [Path('Code/SDKs/GoogleMock/bin/x64/Release')],
        win_x64_performance_libpath = [Path('Code/SDKs/GoogleMock/bin/x64/Release')],
        win_x64_release_libpath     = [Path('Code/SDKs/GoogleMock/bin/x64/Release')]
    )
)
```

**Note**
To cover every configuration declared in the `waf_branch_spec`, the following are duplicated: `win_x64_profile_libpath`, `win_x64_profile_performance`, and `win_x64_release_libpath`.

### Adding and Linking to a Project Dependency

When you want to link against another module built inside the system, the build's `use` parameter handles it.

Update your wscript module to link to the CryPerforce module:

```
def build(bld):

bld.CryEngineModule(
        target          = 'MyEngineModule',
        vs_filter       = 'LyEngine',
        file_list       = 'myenginemodule.waf_files',
        pch             = 'StdAfx.cpp',
        use             = ['CryPerforce'],

win_includes    = [Path('Code/SDKs/GoogleMock/include')],
        win_lib         = ['gmock'],
        win_defines     = ['USE_GMOCK'],
        win_x64_debug_libpath       = [Path('Code/SDKs/GoogleMock/bin/x64/Debug')],
        win_x64_profile_libpath     = [Path('Code/SDKs/GoogleMock/bin/x64/Release')],
        win_x64_performance_libpath = [Path('Code/SDKs/GoogleMock/bin/x64/Release')],
        win_x64_release_libpath     = [Path('Code/SDKs/GoogleMock/bin/x64/Release')]
    )
)
```

## Adding 3D Cloud Shadows

### Adding 3D Cloud Shadows

****

| --- |
| This topic references tools and features that are legacy. To use legacy tools in Lumberyard Editor, turn off the CryEntity Removal gem with the Project Configurator or the command line. For more on legacy features, see the Lumberyard Legacy Reference. |

Rather than casting genuine real-time shadows, 3D clouds rely on a movable texture laid across the whole level, which fakes the look of clouds casting shadows.

**Example 3D Cloud Shadows**

**To add 3D cloud shadows**

1. In the **Rollup Bar**, under **Terrain**, click **Environment**.

1. Under **CloudShadows**, click **Cloud shadow texture** and the folder icon.

1. Within **Preview**, pick an asset.

1. Drag the shadow to wherever you want it in your level.

1. Under **CloudShadows**, tune these parameters:
   + **Cloud shadow speed** – Controls how fast shadows travel across the terrain.
   + **Cloud shadow tiling** – Controls the tiling multiplier applied to the shadow texture.
   + **Cloud shadow brightness** – Controls how bright the shadow is.
   + **Cloud shadow invert** – Turns on inversion of the cloud shadow texture.

## Setting Cloud Shading Parameters

### Setting Cloud Shading Parameters

Where cloud shadows leave brightness alone, cloud shading drives the brightness and color of the clouds in your level. The environment sky together with the sun color shapes the clouds' appearance.

**To set cloud shading parameters**

1. From Lumberyard Editor, open **Tools**, **Other**, **Time Of Day**.

1. Within the **Time of Day Editor**, under **Parameters**, set these **Cloud Shading** properties.
   + **Sun contribution** – Controls how strongly the sun drives cloud brightness.
   + **Sun custom color** – Defines the RGB sun color.
   + **Sun custom color multiplier** – Defines the sun's brightness, applied as a multiplier on the sun custom color.
   + **Sun custom color influence** – Defines how much the sun's color feeds into the color of the clouds.

## Adding Weather Effects

### Adding Weather Effects

Lumberyard supplies an assortment of realistic weather effects to dress up your level environment.

**Topics**
+ [Adding Wind Effects](weather-wind-intro.md)
+ [Adding Clouds](weather-clouds-intro.md)

## Adding Global Wind

### Adding Global Wind

****

| --- |
| This topic references tools and features that are legacy. To keep legacy tools in Lumberyard Editor, disable the CryEntity Removal gem via the Project Configurator or the command line. More information about legacy features is in the Lumberyard Legacy Reference. |

Global wind and breezes touch everything across your level, vegetation included. Set them up like this:

**To set global wind parameters**

1. In the **Rollup Bar**, under **Terrain**, click **Environment**.

1. Under the **EnvState** section, set values for these parameters:
   + **Wind vector** – Speed and wind direction vector. Positive x values are east; positive y values are north.
   + **Breeze generation** – Turns breezes on.
   + **Breeze strength** – Governs how strong the breeze is.
   + **Breeze movement speed** – Governs breeze velocity. Use it for short, sharp gusts of wind.
   + **Breeze variation** – Varies the breeze's speed, strength, and size.
   + **Breeze life time** – Sets how long each breeze lasts, in seconds.
   + **Breeze count** – Sets how many breezes spawn per instance.
   + **Breeze spawn radius** – Radius across which a breeze travels.
   + **Breeze spread** – Sets how widely breeze direction can vary.
   + **Breeze radius** – Sets the radius of a breeze's influence.

## Adding Wind Effects

### Adding Wind Effects

You can build believable wind effects into your level environment.

**Topics**
+ [Adding Global Wind](weather-wind-global.md)
+ [Adding Ocean Wind](weather-wind-ocean.md)
+ [Creating Wind Areas](weather-wind-areas.md)
+ [Adding Localized Wind](weather-wind-local.md)
