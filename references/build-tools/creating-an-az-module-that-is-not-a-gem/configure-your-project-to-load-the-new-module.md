# Creating an AZ Module That Is Not a Gem

<a id="source-e-configure-your-project-to-load-the-new-module"></a> <a id="source-f-add-the-modules-public-interfaces-to-your-projects-include-paths"></a>

When it launches, your project pulls in whichever modules the `dev/<project_assets>/Config/Game.xml` file names — with `Editor.xml` taking that role at Lumberyard Editor startup. Both files are auto-generated and shouldn't be edited by hand.

**To configure your project to load your AZ module**

1. To get your non-gem module picked up by those auto-generated lists, drop the lines below into your `project.json` file (found at `dev/<project_asset_folder>/project.json`):

```
   {
       // ...
       "flavors": {
           "Game": {
               "modules": [
                   "LmbrCentral",
                   "HelloWorld"
               ]
           },
           "Editor": {
               "modules": [
                   "LmbrCentralEditor",
                   "HelloWorld"
               ]
           }
       }
   }
```
**Note**
Your project may have no flavors section at all. Where it's missing, Lumberyard falls back to treating the `LmbrCentral` module as `Game` and the `LmbrCentralEditor` module as `Editor`.

1. Sitting in the dev directory, issue the command below from a command prompt.

```
   Bin64\lmbr.exe projects populate-appdescriptors 
```

That command updates both the `Game.xml` and the `Editor.xml`  files so the `HelloWorld` module shows up in each.

### F. Add the Module's Public Interfaces to Your Project's Include Paths

The final step, making your AZ module's public interfaces reachable to the rest of your project, means telling the project about your module's `include` directory.

**To make your AZ modules public interfaces available to your project**
+ Inside your project's wscript file, adjust the `includes` line so it references your project's include directory, like the example below.

```
  # ...
  includes = [..., bld.Path('Code/Engine/HelloWorld/include')],
  # ...
```


Prerequisites: [owning command, object or section context](start-with-a-gem.md).
