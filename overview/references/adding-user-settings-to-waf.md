# Adding User Settings To Waf, Adding A Game Project, Using Waf

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Adding User Settings to Waf; Adding a Game Project; Using Waf.

## Adding User Settings to Waf

### Adding User Settings to Waf

A fresh user setting can be introduced by editing the `default_settings.json` file inside the `Waf` folder at the root. Follow the conventions already present in that file and adapt them to your needs. Once your setting is in place, at least three utility functions are required so that both the GUI and console can validate it.

Define these utility functions by adding the following to `default_settings.py`:
+ **Getter** – Retrieves the value of your new setting and performs necessary transformations
+ **Validator** (optional) – Validates new values
+ **Hinter** (optional) – Tells GUI the available options

The sections that follow describe each of these functions in more detail.

These functions may also live in any new .py file, provided you register that module at build and configure time. Load the file with this command:

```
(opt.load('<YOUR PYTHON NAME>', tooldir='<DIRECTORY WHERE ITS STORED>')
```

### Getter Function

To fetch the value of your new setting and apply any transformations it needs, Waf invokes the getter function.

Keep to these guidelines:
+ Implement the `@register_attribute_callback` function for your type.
+ Match your function name to the property name declared in the `default_settings` file. So a property named **my_setting** requires a function named **my_setting()**.
+ Choose attribute names that are unlikely to conflict.

The getter/setter sample below takes the current value as input and returns it after validation and transformation have been applied. A comma-separated list of values is expected. The first portion of the function returns the value right away, while the latter portion handles Waf running in interactive or GUI mode.

```
@register_attribute_callback
def enabled_game_projects(ctx, section_name, option_name, value):
    """ Configure all Game Projects enabled by user"""
    if ctx.options.execsolution or not ctx.is_option_true('ask_for_user_input'):
        return value

if LOADED_OPTIONS.get('enabled_game_projects', 'False') == 'False':
        return ''

info_str = ['Specify which game projects to include when compiling and generating project files.']
    info_str.append('Comma separated list of Game names, from the project.json root (SamplesProject, MultiplayerProject) for example')
    # GUI
    if not ctx.is_option_true('console_mode'):
        return ctx.gui_get_attribute(section_name, option_name, value, '\n'.join(info_str))
    # Console
    info_str.append("\nQuick option(s) (separate by comma):")
    project_list = ctx.game_projects()
    project_list.sort()
    for idx , project in enumerate(project_list):
        output = '   %s: %s: ' % (idx, project)
        while len(output) < 25:
            output += ' '
        output += ctx.get_launcher_product_name(project)
        info_str.append(output)
    info_str.append("(Press ENTER to keep the current default value shown in [])")
    Logs.info('\n'.join(info_str))
    while True:
        projects = _get_string_value(ctx, 'Comma separated project list', value)
        projects_input_list = projects.replace(' ', '').split(',')
        # Replace quick options
        options_valid = True
        for proj_idx, proj_name in enumerate(projects_input_list):
            if proj_name.isdigit():
                option_idx = int(proj_name)
                try:
                    projects_input_list[proj_idx] = project_list[option_idx]
                except:
                    Logs.warn('[WARNING] - Invalid option: "%s"' % option_idx)
                    options_valid = False
        if not options_valid:
            continue
        projects_enabled = ','.join(projects_input_list)
        (res, warning, error) = ATTRIBUTE_VERIFICATION_CALLBACKS['verify_enabled_game_projects'](ctx, option_name, projects_enabled)
        if error:
            Logs.warn(error)
            continue
        return projects_enabled
```

This next example is simpler: it handles a plain string entry, with no enumerations such as bool and no validation step.

```
@register_attribute_callback
def out_folder_linux64(ctx, section_name, option_name, value):
    """ Configure output folder for linux x64 """
    if not _is_user_input_allowed(ctx, option_name, value):
        Logs.info('\nUser Input disabled.\nUsing default value "%s" for option: "%s"' % (value, option_name))
        return value

# GUI / console mode
    if not ctx.is_option_true('console_mode'):
        return ctx.gui_get_attribute(section_name, option_name, value)

return _get_string_value(ctx, 'Linux x64 Output Folder', value)
```

### Validator Function

Although Waf needs only the getter, implementing additional functions such as the validator lets you check input or hand the GUI something richer than raw strings.

Keep to these guidelines:
+ Implement the `@register_verify_attribute_callback` function and name it **verify_(*your_option_name*)**.
+ Pass into the function the value parameter, which is the current raw value.
+ Return a tuple of Bool, String, ErrorString. The first bool specifies whether or not validation is okay.

The validator sample below guards against tripping the duplicate check (such as a list like "SamplesProject,SamplesProject,SamplesProject") or supplying an unacceptable list (such as "ASDJASUIDIASJDA").

```
@register_verify_attribute_callback
def verify_enabled_game_projects(ctx, option_name, value):
    """ Configure all Game Projects which should be included in Visual Studio """
    if not value:
        return True, "", "" # its okay to have no game project
    if (len(value) == 0):
        return True, "", ""
    if (value[0] == '' and len(value) == 1):
        return True, "", ""
    project_list = ctx.game_projects()
    project_list.sort()
    project_input_list = value.strip().replace(' ', '').split(',')
    # Get number of occurrences per item in list
    num_of_occurrences = Counter(project_input_list)
    for input in project_input_list:
        # Ensure spec is valid
        if not input in project_list:
            error = ' [ERROR] Unkown game project: "%s".' % input
            return (False, "", error)
        # Ensure each spec only exists once in list
        elif not num_of_occurrences[input] == 1:
            error = ' [ERROR] Multiple occurrences of "%s" in final game project value: "%s"' % (input, value)
            return (False, "", error)
    return True, "",
```

### Hinter Function

The optional hinter function is how Waf feeds the GUI a list of available options. It comes in handy, for instance, when you have a string list that allows one or several values constrained to specific choices (enums).

Keep to these guidelines:
+ Implement the `@register_hint_attribute_callback` function and name it **hint_(*your_option_name*)**.
+ Ignore the value parameter passed, which is the current value.
+ Return a tuple of display value list, actual value list, help text list, multi or single. All three input lists should be the same length. The values in these lists are what's displayed in the GUI, the values to set if selected, and the text to display as extra information for an option, respectively.

A hinter function looks like the example below.

```
@register_hint_attribute_callback
def hint_enabled_game_projects(ctx, section_name, option_name, value):
    """ Hint list of specs for projection generation """
    project_list = ctx.game_projects()
    project_list.sort()
    desc_list = []
    for gameproj in project_list:
        desc_list.append(ctx.get_launcher_product_name(gameproj))
    return (project_list, project_list, desc_list, "multi")
```

To watch how Waf applies hinting, launch Waf in GUI mode and run this command: `lmbr_waf.bat show_option_dialog`

An options dialog box appears, which you can inspect to see hinting in action.

## Adding a Game Project

### Adding a Game Project

To register a game project with the Lumberyard Waf build system, the easiest and recommended route is the Project Configurator. This standalone application tells the Waf build system which game projects and assets belong in a game build. For more information, see [Creating Lumberyard projects](configurator-intro.md).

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
+ [Creating the Project Definition](#add-game-project-project-definition)
+ [Creating a Game Module](#add-game-project-game-module)
+ [Updating the User Settings](#add-game-project-user-settings)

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

### Create a wscript file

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

## Using Waf

### Using Waf

**Topics**
+ [Adding a Game Project](waf-using-game-project.md)
+ [Adding a Spec](waf-using-spec.md)
+ [Adding a Build Module](waf-using-module.md)
+ [Launching the Game Project](waf-launching-project.md)
