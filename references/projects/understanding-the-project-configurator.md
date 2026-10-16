# Understanding the Project Configurator

<a id="source-understanding-the-project-configurator-creating-lumberyard-projects-c-best-practices-for-amazon-lumberyard-tracing-"></a> <a id="source-overview"></a> <a id="source-understanding-the-project-configurator"></a> <a id="source-understanding-the-project-configurator-1"></a> <a id="source-set-default-active-project"></a> <a id="source-create-a-new-project"></a> <a id="source-enable-or-disable-gems"></a> <a id="source-create-a-new-gem"></a>

| --- |
| This feature is in [preview] release and is subject to change.  |

The Project Configurator is the application you use to set the options governing how your game project builds and edits. Keep these changes in mind as you work with it.

**Topics**
+ [Set Default (Active) Project](understanding-the-project-configurator.md)
+ [Create a New Project](understanding-the-project-configurator.md)
+ [Enable or Disable Gems](understanding-the-project-configurator.md)
+ [Create a New Gem](understanding-the-project-configurator.md)

### Set Default (Active) Project

Setting the default (active) project causes the Project Configurator to update the following files with the information shown:

`lumberyard_version\dev\bootstrap.cfg`
The `sys_game_folder` property names the project the editor and PC launcher will try to load (for instance, `sys_game_folder=SamplesProject`).

`lumberyard_version\dev\_WAF_\user_settings.options`
The `enabled_game_projects` property is a comma-separated list naming one or more projects to pull into a build.

### Create a New Project

Creating a new project in the Project Configurator triggers several things:
+ The Project Configurator builds the new project from the `EmptyTemplate`. That template lives in the `lumberyard_version\dev\ProjectTemplates\EmptyTemplate` directory.
+ Whatever is in `lumberyard_version\dev\ProjectTemplates\EmptyTemplate\code\EmptyTemplate` gets copied into the following directory:

`lumberyard_version\dev\code\NewProjectName`
+ Whatever is in `lumberyard_version\dev\ProjectTemplates\EmptyTemplate` gets copied into the following directory:

`lumberyard_version\dev\NewProjectName`
+ Across both new directories, `EmptyTemplate` is swapped out for your new project's name, covering both file names and file contents.

For more on templates, see [Project Templates](../cloud-services/framework/cloud-gem-framework-and-resource-manager-versioning/project-code-directories.md).

### Enable or Disable Gems

Enabling or disabling a gem in a project makes the Project Configurator revise the list of enabled gems kept in `lumberyard_version\dev\Game_Project\gems.json`.

For more, see [Enabling Gems](../gems/enabling-gems.md).
+ Enabling a gem appends that gem's name to the list in `gems.json`.
+ Disabling a gem strips that gem's name out of the list in `gems.json`.
+ Either enabling or disabling a gem revises the `Editor.xml` and `Game.xml` files. Those live in the `lumberyard_version\dev\Game_Project\Config` directory. They instruct Lumberyard which `.dll` files to load for the gems you choose.
**Note**
The `Editor.xml` and `Game.xml` files change only when you enable or disable gems whose `gem.json` file has `"LinkType":"Dynamic"`. For more, see [Gem JSON File](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/gems-system-structure.md#gem-json-file).

### Create a New Gem

Using the Project Configurator to create a gem causes the following:
+ The gem template's content (which belongs to the Project Configurator resources and can't be reached directly) is copied into the `lumberyard_version\dev\Gems\Gem_Name` directory.
+ Strings carrying the gem name in the copied content are swapped for your gem's name to produce a valid gem.

For more, see [Creating a Gem](../gems/creating-a-gem.md).
