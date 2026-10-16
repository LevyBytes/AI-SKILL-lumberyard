# Adding a Spec: Adding the Spec File to the Visual Studio Solution Generator, Building the Spec

<a id="source-adding-the-spec-file-to-the-visual-studio-solution-generator"></a> <a id="source-building-the-spec"></a>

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


Prerequisites: [owning Adding a Spec context](creating-a-new-project-spec-json-file.md).
