# Creating a Project for Your macOS Games: Creating a Project for Your macOS Games

<a id="source-creating-a-project-for-your-macos-games"></a> <a id="source-creating-a-project-for-your-macos-games-1"></a>

This feature is in preview release and is subject to change.

The topics under [Create macOS projects in Lumberyard](create-mac-os-projects-in-lumberyard.md) walk through the bundled Samples Project to show how Lumberyard builds game assets, shaders, and macOS applications. The very same instructions apply when you set up a project for your own macOS game.

**Note**
Confirm you have the prerequisites (see [Create macOS projects in Lumberyard](create-mac-os-projects-in-lumberyard.md)) and that your Mac is correctly configured to compile for macOS computers.

**To create a project for your macOS game**

1. On the PC, create a new project with the Project Configurator. For information, see [Creating Lumberyard projects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-intro.md).

1. Commit the new project to your revision control system, then check it out onto your Mac.

1. Open the `user_settings.options` file (found in the `lumberyard_version\dev\_WAF_` directory) and set `enabled_game_projects` to the name of the project you just created:

```
   [Game Projects]
   enabled_game_projects = MyProject
```

To build several projects at once, separate the project names with commas:

```
   [Game Projects]
   enabled_game_projects = SamplesProject,MyProject,OtherProject
```

1. From a command line window, configure and build your project following the instructions on the [Building macOS Games](building-mac-os-games.md) and [Running macOS Games](running-mac-os-games.md) pages.
**Note**
With multiple projects enabled, you can switch among the targets inside your Xcode project.
