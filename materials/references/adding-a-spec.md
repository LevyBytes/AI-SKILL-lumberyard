# Adding A Spec, Working With The River Component

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Adding a Spec; Working with the River Component.

## Adding a Spec

### Adding a Spec

The Waf spec system offers a template for producing Visual Studio solutions and describes a build filter that decides which modules are built for given platforms and configurations. By design, the generic Waf build system encompasses every project declared through the wscript system, which runs recursively over the root directory structure. When no spec is given for a build or clean command, the Waf build system tries to build all modules supported by the chosen target platform and configuration. That platform and configuration support is declared in each module's wscript definitions. For more information, see [Adding a Build Module](waf-using-module.md).

A project spec file gathers modules and definitions for one specific build pipeline. Such files come in handy for pulling in existing modules or attaching new ones to your game project's build dependencies.

A spec file isn't needed when you build the debug or profile configurations and their `_dedicated` counterparts, because those two configurations build out of Lumberyard as modular shared components. In the performance and release configurations, by contrast, every module flagged as a `CryEngineModules` is built monolithically, meaning it goes into one executable. That creates conflicts among similar modules that support the same platform and configuration. For now, the spec file is required in that case so you can target which specific modules get built into the monolithic `.exe` files.

**Topics**
+ [Creating a New Project Spec JSON File](#add-spec-new-json-file)
+ [Adding the Spec File to the Visual Studio Solution Generator](#add-spec-vs-solution-generator)
+ [Building the Spec](#add-spec-build-spec)

**Topics**
+ [Creating a New Project Spec JSON File](#add-spec-new-json-file)
+ [Adding the Spec File to the Visual Studio Solution Generator](#add-spec-vs-solution-generator)
+ [Building the Spec](#add-spec-build-spec)

### Creating a New Project Spec JSON File

In the example below, a spec file named `my_game` pulls in the game engine modules as a foundation plus custom modules for Windows. The spec file also defines a custom #define for Windows builds.

Configure the values for whichever modules you want the spec file to include (and, optionally, the target platform and configuration). The spec file can isolate `target_platform` modules for multiplatform builds.

Create a spec file called `my_game.json` with the following:

```
{
    "description"           : "Configuration to build the Woodpecker",
    "visual_studio_name"    : "Woodpecker",
    "comment"               : "This is meant to only compile tools on Windows.",
    "disable_game_projects" : true,
    "platforms" : ["win"],
    "configurations" : ["debug","profile"],

"modules" :
    [
        "AzCore",
        "AzFramework",
        "AzToolsFramework",
        "GridMate",
        "LuaIDE",
        "Profiler"
    ]
}
```

The spec files carry the `.json` extension and live in the `lumberyard_version\dev\_WAF_\specs` directory. For more about Waf spec files, see [Waf Spec Files (*.json)](waf-files-spec-file.md).

****

| Spec | Description |
| --- | --- |
| all.json | A configuration covering every target. |
| dedicated_server.json | A configuration that builds dedicated servers for whichever projects are enabled. |
| external_sdks.json | A configuration that builds the externally distributed binary-only libraries. |
| game_and_engine.json | A configuration that builds both the engine and the game projects. |
| pipeline.json | A configuration that builds Pipeline Only for the Resource Compiler, plus the Maya, 3ds Max, and Photoshop plugins when Visual Studio 2010 and 2012 are present. Use Profile or Debug mode only (Release mode applies just to the 3ds Max plugin) |
| resource_compiler.json | A configuration that builds the Resource Compiler alone. |
| shadercachegen.json | A configuration that builds the shadercache generator alone. |
| tools.json | A configuration that builds the nonessential tools. |

### Adding the Spec File to the Visual Studio Solution Generator

Adding the spec file to the Visual Studio solution is optional.

**To add the spec file to the Visual Studio solution**

1. In a text editor, edit the `specs_to_include_in_project_generation` value in the `user_settings.options` file to add your spec file to the Visual Studio solution:

```
   [Visual Studio Project Generator]
   generate_vs_projects_automatically = True
   visual_studio_solution_name = LumberyardSDK
   visual_studio_solution_folder = Solutions
   specs_to_include_in_project_generation = MySpec1, MySpec2, MySpec3
   ```

1. Enter the following command to regenerate the Visual Studio solution:

```
   lmbr_waf.bat configure
   ```

### Building the Spec

Once the new spec is saved, take one of these actions:
+ Build the spec using Visual Studio (if you followed the steps above to add the spec to Visual Studio).
+ Build the spec from the command line by entering the following command for your version of Visual Studio:

```
  lmbr_waf build_win_x64_vs2017_profile -p MySpec
  ```

Whatever game project is named in the `user_settings` is built by the `build` command, even when that module isn't declared in the spec. The one exception is when the `disable_game_projects` option is set to **True**.

## Working with the River Component

### Working with the River Component

The procedures that follow show how to create a river and adjust its look.

**Contents**
+ [Creating a River](#creating-river)
+ [Modifying the River Width](#modifying-river-width)
+ [Erasing River Vegetation](#erasing-river-vegetation)
+ [Setting River Material Properties](#setting-river-material-properties)

### Creating a River

For a convincing river, use the **River** component's **Carve River Bed** tool to shape the surrounding terrain. The tool digs out a riverbed and raises riverbanks along the edges so they sit above the river's water level.

The riverbed can also take a texture distinct from the terrain around it, which is handy when the water reads as translucent. For more on painting the terrain, see [Painting Terrain Texture Layers](terrain-texture-layers-paint.md).

**To create a river**

1. [Create an entity.](creating-entity.md)

1. [Add](component-working-adding.md) the **River** component.

1. Add the **[Spline](component-spline.md)** component.

The path and shape of the river come from the **Spline** component. For how to add, remove, and edit individual points, see the **[Spline](component-spline.md)** component.

1. Under **Terrain Editing**, set values for these parameters:
   + **Border width** – Sets how wide the slope is on the river's sides.
   + **Embankment height** – Sets how tall the hills on the river edges are. When the river sits at ground level, this parameter makes it look like the water flows in the riverbed.
   + **Depth of the river bed** – Sets how deep the riverbed is.
   + **Riverbed width offset** – Sets the riverbed's width relative to the river's width. A value of `0`, for instance, makes the riverbed match the river's width; `-1` makes it one meter narrower than the river; `1` makes it one meter wider.

1. Click **Carve River Bed**.

**Example**
A river sitting on the ground before any riverbed is carved.

A river with a **Border width** of `5.0`, **Embankment** of `1.0`, **Depth** of `2.0`, and **River bed offset** of `-1`.

A river with a **Border width** of `10.0`, **Embankment** of `3.0`, **Depth** of `2.0`, and **River bed offset** of `-1`.

You can also drop the river beneath ground level and carve the riverbed there, which yields a different kind of terrain deformation.
A river with a **Border width** of `10.0`, **Embankment** of `1.0`, **Depth** of `2.0`, and **River bed offset** of `-1`. This river sits below ground level.

### Modifying the River Width

The **Global width** parameter lets you change the river's width. It affects every point along the river.

For finer control over width, adjust individual points through the **Per-Vertex Width Modifiers** parameter.

**To adjust the width of individual points**
+ In the **River** component, enter a negative or positive number for the element you want to change.

A negative number subtracts from the **Global Width** parameter and a positive number adds to it. A value of `0` leaves that point at global width.
**Example**

This river's global width is 2, and the width at the selected point is set to `5`, so the total width there comes to `7`.

### Erasing River Vegetation

Vegetation along the river's borders can be erased.

**To erase vegetation**

1. In the **River** component, for **Vegetation Editing**, set the **Erase width**. This sets how much vegetation gets erased at the river's edges.

1. Set the **Erase variance**. This parameter randomizes vegetation removal so the edge looks more natural.

### Setting River Material Properties

The road material has to use the [WaterVolume Shader](shader-ref-watervolume.md).

**To set the river material**

1. Press **M** or go to **Tools**, **Material Editor**

1. Choose the **defaultRiver** material or another river material that fits.

For details on the **WaterVolume Shader** properties, see [WaterVolume Shader](shader-ref-watervolume.md).
