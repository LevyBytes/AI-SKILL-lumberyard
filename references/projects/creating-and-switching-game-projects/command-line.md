# Creating and Switching Game Projects: [ Command Line ], Choosing a Game Project to Open, Switching Game Projects

<a id="source--command-line-"></a> <a id="source-choosing-a-game-project-to-open"></a> <a id="source-switching-game-projects"></a>

When creating a game project from the command line, entering `lmbr` lists every command available to you through [Lmbr.exe](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lmbr-exe.md).

**To create a game project from a command line**

1. At a command-line prompt, go to the following directory:

`lumberyard_version\dev\Tools\LmbrSetup\Win\`

1. To create your project, enter the following command.

   lmbr projects create MyNewProject

1. To mark your new project as the default or active one, enter the following command.

   lmbr projects set-active MyNewProject

1. To set Lumberyard up to run this project, go to the following directory: `lumberyard_version\dev\`

1. Enter the following command.

   lmbr_waf configure

1. Build the game project.

For more, see [Building Lumberyard projects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md).

------

### Choosing a Game Project to Open

Use the Project Configurator to choose the default game project that Lumberyard Editor opens.

**To open a game project**

1. Open the Project Configurator however you prefer:
   + From the desktop, double-click the Project Configurator icon
   + Open the Lumberyard Project Configurator, located at `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. As an example, with Visual Studio 2017 as the build platform, the Project Configurator sits at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. On the **Summary** page, pick the project and click **Set as default**.

1. (Optional) Click **Enable Gems** and choose the extra features and assets you want on hand to design your game. Picking a gem marked **Code & Assets** means you have to build your project from a command line.

For more, see [Building Lumberyard projects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md).

1. (Optional) Choose **Advanced Settings** and confirm the **System entity** and **Memory** settings suit your project.

1. Close the Project Configurator.

1. Once the default project is set, open Lumberyard Editor however you prefer:
   + From the desktop, double-click the Lumberyard Editor icon
   + For Visual Studio 2017, go to the `lumberyard_version\dev\Bin64vc141` directory and double-click `Editor.exe`
   + For Visual Studio 2019, go to the `lumberyard_version\dev\Bin64vc142` directory and double-click `Editor.exe`

On that first launch, and every time you change projects, Asset Processor runs in the background. It looks after your assets and project files. As Lumberyard Editor comes up, you'll see status messages appear.

For more, see [Using Asset Processor](../../assets/pipeline/using-asset-processor.md).

### Switching Game Projects

Switching projects means you have to close Lumberyard Editor first. Then, with the Project Configurator, you name a different project along with its gems and system settings for the editor to open.

When switching projects, you can name the following:
+ Name of the project to open
+ (Optional) Gems enabled for the project
+ (Optional) System settings for the editor to use

**To switch game projects**

1. In Lumberyard Editor, choose **File**, **Project Settings**, **Switch Projects**.

1. The Project Configurator can't open until Lumberyard Editor is closed. In the dialog box, choose **Save**.

1. Follow the steps in [Choosing a Game Project to Open](command-line.md).



Prerequisites: [owning Creating and Switching Game Projects context](project-templates.md).
