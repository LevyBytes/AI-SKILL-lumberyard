# Adding a Game Project: Adding a Game Project, Creating the Project Definition, Creating a Game Module

<a id="source-adding-a-game-project"></a> <a id="source-adding-a-game-project-1"></a> <a id="source-creating-the-project-definition"></a> <a id="source-creating-a-game-module"></a>

To register a game project with the Lumberyard Waf build system, the easiest and recommended route is the Project Configurator. This standalone application tells the Waf build system which game projects and assets belong in a game build. For more information, see [Creating Lumberyard projects](../../../projects/creating-lumberyard-projects.md).

Alternatively, you can register a game project through these steps:
+ Create the project definition
+ Create a game module
+ Update the user settings to include the game

**Note**
One way to build your game project is to set up the project first (see the steps below) and then write a spec covering only the game (no modules, just the basic spec values):

```
{
    "description": "Configuration to build the My Game",
    "visual_studio_name": "My Game"
}
```
Once the project is correctly defined and every source file sits in the right place, set the **enabled_game_projects** value in the `user_settings.options` file. Setting this value narrows the Visual Studio solution down to the launcher projects plus your game project.

**Topics**
+ [Creating the Project Definition](creating-the-project-definition.md)
+ [Creating a Game Module](creating-the-project-definition.md)
+ [Updating the User Settings](create-a-wscript-file.md)

### Creating the Project Definition

The procedure that follows uses `Code/MyGame` for the project source folder and `MyGame` for the project folder. Your game's module root is referenced by `code_folder`, while `project_directory` points at the game-specific assets. This file can hold as many game projects as you like, and you control which ones get built.

**To create the project definition**

1. Go to the SDK root and find the `Code` folder along with the `project directory`. Your game code folder normally lives beneath these.

1. Pick a name for your project. This example uses **My Game**.

1. Place the new game project's definitions into the `project.json` file (found in the game project folder under the `lumberyard_version\dev` directory). For this example, add **My Game** to the SDK:

```
       "project_name"      : "SamplesProject",
       "product_name"      : "Samples Project",
       "executable_name"   : "SamplesProjectLauncher",
       "code_folder"       : "Code/SamplesProject",
       "modules"           : ["SamplesProject"],
       "project_id": "{D882E365-54D6-586E-BD78-2650F3057D49}",
       "sys_game_folder"   : "SamplesProject",
       "sys_dll_game"      : "SamplesProject",
```

### Creating a Game Module

With the game project definition set, you can move on to building a game module. A game module consists of wscript files, source files, and a waf_files configuration file. Keep the game source code and the resources in separate folders, both placed beneath the `code_folder` you named earlier. This example puts folders named **GameSource** and **Resources** under the `Code/MyGame` directory.
