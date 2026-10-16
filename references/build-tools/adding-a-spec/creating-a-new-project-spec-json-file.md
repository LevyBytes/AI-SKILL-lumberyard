# Adding a Spec: Adding A Spec, Working With The River Component, Overview, Adding a Spec, Creating a New Project Spec JSON File

<a id="source-adding-a-spec-working-with-the-river-component"></a> <a id="source-overview"></a> <a id="source-adding-a-spec"></a> <a id="source-adding-a-spec-1"></a> <a id="source-creating-a-new-project-spec-json-file"></a>

The Waf spec system offers a template for producing Visual Studio solutions and describes a build filter that decides which modules are built for given platforms and configurations. By design, the generic Waf build system encompasses every project declared through the wscript system, which runs recursively over the root directory structure. When no spec is given for a build or clean command, the Waf build system tries to build all modules supported by the chosen target platform and configuration. That platform and configuration support is declared in each module's wscript definitions. For more information, see [Adding a Build Module](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-using-module.md).

A project spec file gathers modules and definitions for one specific build pipeline. Such files come in handy for pulling in existing modules or attaching new ones to your game project's build dependencies.

A spec file isn't needed when you build the debug or profile configurations and their `_dedicated` counterparts, because those two configurations build out of Lumberyard as modular shared components. In the performance and release configurations, by contrast, every module flagged as a `CryEngineModules` is built monolithically, meaning it goes into one executable. That creates conflicts among similar modules that support the same platform and configuration. For now, the spec file is required in that case so you can target which specific modules get built into the monolithic `.exe` files.

**Topics**
+ [Creating a New Project Spec JSON File](creating-a-new-project-spec-json-file.md)
+ [Adding the Spec File to the Visual Studio Solution Generator](adding-the-spec-file-to-the-visual-studio-solution-generator.md)
+ [Building the Spec](adding-the-spec-file-to-the-visual-studio-solution-generator.md)

**Topics**
+ [Creating a New Project Spec JSON File](creating-a-new-project-spec-json-file.md)
+ [Adding the Spec File to the Visual Studio Solution Generator](adding-the-spec-file-to-the-visual-studio-solution-generator.md)
+ [Building the Spec](adding-the-spec-file-to-the-visual-studio-solution-generator.md)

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

The spec files carry the `.json` extension and live in the `lumberyard_version\dev\_WAF_\specs` directory. For more about Waf spec files, see [Waf Spec Files (*.json)](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-files-spec-file.md).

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
