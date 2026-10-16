# Upgrading Lumberyard: Upgrading Your Game Projects

<a id="source-upgrading-your-game-projects"></a>

With Lumberyard upgraded, you can move on to upgrading each of your game projects.

**To upgrade your game project**

1. Copy your project's code (in the `lumberyard_version\dev\Code\project_name` directory) and its game folder (in the `lumberyard_version\dev\project_name` directory) into the new Lumberyard directory.

1. Create a `project.json` file for your project containing the following:

```
   {
       "project_name": "project_name",
       "product_name": "project_name",
       "executable_name": "project_nameLauncher",
       "code_folder": "Code/project_name",
       "modules" : ["project_name"]
   }
```

Swap every occurrence of *project_name* for your project's name.

For instance, if your project were named MyProject, the `project.json` file would read:

```
   {
       "project_name": "MyProject",
       "product_name": "MyProject",
       "executable_name": "MyProjectLauncher",
       "code_folder": "Code/MyProject",
       "modules" : ["MyProject"]
   }
```

1. Save the `project.json` file into the `lumberyard_version\dev\project_name` directory.

1. Run the Project Configurator (in the `lumberyard_version\dev\Bin64` directory) and set your game project as the default. Close the Project Configurator when you're done.

1. Edit the `wscript` file (in the `lumberyard_version\dev\Code\project_name\Game` directory) so that the includes beneath `#Common` look like this:

```
   #==============================
   # Common
   #==============================
           includes    = [ '.' ,
                           bld.Path('Code/CryEngine/CryCommon'),
                           bld.Path('Code/CryEngine/CryAction')],
```

1. From a command line window, go to the new `dev` directory and run the build command matching your Visual Studio version:

```
   lmbr_waf build_win_x64_vs2017_profile -p all
```


Prerequisites: [owning command, object or section context](with-an-existing-version-in-source-control.md).
