# Projects Commands: Projects Commands

<a id="source-projects-commands"></a> <a id="source-projects-commands-1"></a>

The commands below let you create and modify game projects.

**list**
Shows every project in the current engine directory.

```
lmbr projects list
```

**create**
Builds a new project from `EmptyTemplate` (found at `dev\ProjectTemplates\EmptyTemplate`) as its template.

```
lmbr projects create project_name
```

**get-active**
Shows the active project's name.

```
lmbr projects get-active
```

**set-active**
Makes the named project active for building and running Lumberyard. This command edits `_WAF_\user_settings.options` and `bootstrap.cfg` so they point at the named project.

```
lmbr projects set-active project_name
```

**populate-appdescriptors**
Fills the appdescriptors files in from the gems list. Changing gems through the Project Configurator makes Lumberyard refresh the application descriptor files for you. After hand-editing a `gems.json` file, run this command to refresh these two application descriptor files inside a project's asset directory:
+ `dev/project_asset_directory/Config/Game.xml`
+ `dev/project_asset_directory/Config/Editor.xml`

```
      lmbr projects populate-appdescriptors
```
