# Troubleshooting: Troubleshooting

<a id="source-troubleshooting"></a> <a id="source-troubleshooting-1"></a>

| --- |
| This feature is in [preview] release and is subject to change.  |

Consult the following if you run into problems while using the Project Configurator.

**Perforce integration**
With Perforce integration switched on for the tooling, the Project Configurator checks out the files below from Perforce on its own. Without it, clear the read-only flag by hand:
+ `project_asset_folder\gems.json`
+ `project_asset_folder\game.cfg`
+ `lumberyard_version\bootstrap.cfg`
+ `lumberyard_version\dev\game_project_folder\project.json`

**Cannot create a new project**
Confirm that the `lumberyard_version\dev\game_project_folder\project.json` file can be written to.

Check that the name you entered is valid and free of special characters or whitespace.

**Cannot enable or disable a gem**
Confirm the `project_asset_folder\gems.json` file is writable before you try to save gem enable/disable changes.

**New project or gem does not appear in Visual Studio**
Confirm you've run `lmbr_waf configure` from a command line, which rebuilds the Visual Studio solution to take in the new project or gem.

Should the project or gem still be missing from Visual Studio, verify that the `enabled_game_projects` field in the `lumberyard_version\dev\_WAF_\user_settings.options` file names your project.

**Wrong project gets loaded in Lumberyard Editor**
Confirm that `lumberyard_version\dev\bootstrap.cfg` is writable. Then open the Project Configurator, pick the project to open, and choose **Set as default**.

Also verify that the `sys_game_folder` field in the `lumberyard_version\dev\bootstrap.cfg` file names your project.
