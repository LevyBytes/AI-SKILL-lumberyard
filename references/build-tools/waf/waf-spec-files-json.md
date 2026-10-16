# Waf Spec Files \(\*\.json\): Waf Spec Files \(\*\.json\), Waf Spec Files (*.json), Platform-specific Entry Values, Spec File Format Specification

<a id="source-waf-spec-files-json"></a> <a id="source-waf-spec-files-json-1"></a> <a id="source-platform-specific-entry-values"></a> <a id="source-spec-file-format-specification"></a>

Waf spec files let you state which modules a build configuration pulls in. Treat every setting as mandatory unless it is called out otherwise.

A spec normally lists every module needed to build a game project. These ship with the engine SDK in Lumberyard:
+ **`game_and_engine.json`** – Specs to build the sample game and engine
+ **`resource_compiler.json`** – Specs to build the Resource Compiler
+ **`pipeline.json`** – Specs to build the pipeline tools
+ **`all.json`** – Specs to build all projects

Here is a sample `*.json` file showing how a spec file is laid out:

```
{
    "description"           : "Configuration to build the my game",
    "visual_studio_name"    : "My Game",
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

**Note**
With the `disable_game_projects` keyword set, the games named in the `project.json` file are left uncompiled. It defaults to false, so by default the specs do compile the game projects.

### Platform-specific Entry Values

The entry values in the table can be aimed at chosen platforms and/or configurations. A spec might, for example, build particular modules for win_x64, or build different modules under certain configurations.
+ **modules** – Includes in the build all modules defined by this key, regardless of platform and configuration.
+ **win_x64_modules** – Includes in the win_64 build all modules defined by this key, regardless of configuration.

Lists that overlap get merged into one list according to the build command.

### Spec File Format Specification

A JSON-based spec file is, in general form, a dictionary of keyword values. The keywords you can use and what each means are listed in the table below.

****

| Keyword Value | Description |
| --- | --- |
| comment | Extra comments you want to add to the spec file. |
| configurations | The configurations this spec supports, given as a list. Put another way, the spec builds its listed modules only when the current configuration shows up in that list. It works as an AND against the platforms value. |
| description | A description of the spec file. |
| disable_game_projects | A flag marking that this spec's build leaves out the game projects defined in project.json. |
| platforms | The platforms this spec supports, given as a list. Put another way, the spec builds its listed modules only when the current target platform appears in that list. |
| platform_configuration_defines | [details available on the AWS documentation website] |
| visual_studio_name | The name of the generated Visual Studio solution, which sets this build spec apart from a build configuration. |
