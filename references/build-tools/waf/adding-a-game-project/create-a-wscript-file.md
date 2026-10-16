# Adding a Game Project: Create a wscript file, Create source files, Create a waf_files configuration file, Updating the User Settings

<a id="source-create-a-wscript-file"></a> <a id="source-create-source-files"></a> <a id="source-create-a-waf_files-configuration-file"></a> <a id="source-updating-the-user-settings"></a>

Since Waf finds wscript files by recursing through other wscript files, the `Code/MyGame` folder needs a minimal wscript that recurses into the `GameSource` folder.

Create a file with the following:

```
SUBFOLDERS = ['GameSource']
               
def build(bld):
    bld.recurse(SUBFOLDERS)
```

The next task is to add the source code under the `GameSource` folder. Put all your source files there, together with the matching Waf source file configuration (for example, `MyGame.waf_files`) to pull your game files in.

In the GameSource folder, add a wscript that lays out your game's build configuration:

```
def build(bld):
              bld.CryEngineModule(
               	 
               	        target      = 'MyGame',
               	        vs_filter   = 'Game/MyGame',
               	        file_list   = 'MyGame.waf_files',
               	        pch         = 'StdAfx.cpp',
               	        includes    = [ '.' , '..',
               	                        Path('Code/CryEngine/CryCommon'),
               	                        Path('Code/CryEngine/CryAction'),
               	                        Path('Code/CryEngine/CryNetwork')]
               	   )
```

### Create source files

Every game project begins with a source file. To rely on pre-compiled headers, you must supply standard `StdAfx.h` and `StdAfx.cpp` files. This example creates one C++ file alongside its header file (`MyGameMain.cpp` and `MyGameMain.h`).

### Create a waf_files configuration file

The waf_files configuration file is what pulls the source files into the game module. This example creates a file named `MyGame.waf_files` and assigns it to the project. That file lists the four files you produced in the previous step.

Create a waf_files configuration file called `MyGame.waf_files` with the following:

```
{
    "auto": {
        "Source Files": ["MyGameMain.cpp"],
        "Header Files": ["MyGameMain.h"]
    },
    "none": {"Root": [
        "StdAfx.h",
        "StdAfx.cpp"
    ]}
}
```

### Updating the User Settings

Last, update enabled_game_projects so it includes, or is set exclusively to, the new game project. Any of the following approaches works:
+ In a text editor, edit the `user_settings.options` file (in the `lumberyard_version\dev\_WAF_\` directory) to set the value for the `enabled_game_projects`. The following example sets `MyGame` as the only game project generated. You can use a comma-separated list to include multiple game projects in the final solution.

```
  [Game Projects]
  enabled_game_projects = MyGame
```
+ Update game projects with the Lumberyard Waf GUI.

To launch the GUI, open a command line window, change to the `lumberyard_version\dev\` directory, and run this command:

```
     lmbr_waf show_option_dialog
```

In the Lumberyard Waf window, click **Game Projects** and pick your new project. Selecting more than one project is allowed.
![Use the Lumberyard WAF GUI to select your new project.]
+ Build the project with the following command for your version of Visual Studio. Use `--enabled-game-projects=MyGame` to override every build command. This does not include the project in the generated solution, but it sets specific game projects to build during the build commands.

```
  lmbr_waf build_win_x64_vs2017_debug -p game_and_engine --enabled-game-projects=MyGame
```


Prerequisites: [owning command, object or section context](creating-the-project-definition.md).
