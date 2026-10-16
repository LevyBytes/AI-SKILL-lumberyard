# Creating and Switching Game Projects: [ Project Configurator ]

<a id="source--project-configurator-"></a>

**To create a game project in the Project Configurator**

1. Open the Project Configurator however you prefer:
   + Open Lumberyard Setup Assistant and, on the **Summary** page, click **Configure project**
   + Open the Lumberyard Project Configurator, located at `lumberyard-version\dev\Bin64BuildPlatform\ProjectConfigurator.exe`. As an example, with Visual Studio 2017 as the build platform, the Project Configurator sits at `lumberyard-version\dev\Bin64vc141\ProjectConfigurator.exe`.

1. In the Project Configurator, click **Create new**.
**Note**
Should **Create new** be unavailable, open Lumberyard Setup Assistant and select **Compile the game code**.
In Lumberyard version 1.23, creating new projects requires that the following options be selected:
**Run your game project**
**Run the Lumberyard Editor and tools** – Use Lumberyard Editor to create a game
**Compile the game code*** – Compile the game code to include any changes that you have made
**Compile the engine and asset pipeline*** – Compile the engine code and asset pipeline to include any changes that you have made
**Compile the Lumberyard Editor and tools*** – Compile Lumberyard tools to include any changes that you have made
*Selecting any of these may require extra steps, such as installing Microsoft Visual Studio. When that's the case, those steps appear on the **Install software** and **Required SDKs** pages. Follow Lumberyard Setup Assistant's instructions to get the software and third-party SDKs that aren't already installed.

1. In the **Create a new project** window, do the following:

1. Enter a name for your project.

Only alphanumeric characters are allowed. Steer clear of special characters or spaces in the name. Avoid lone C++ keywords like if, while, break, new, and virtual.

1. Choose one of the following: **Default** or **Empty**.

1. Click **Create project**.

1. After your project is created, click **Continue**.

1. In the Project Configurator, pick the new project and click **Set as default** so Lumberyard Editor loads it by default.

1. (Optional) Click **Enable Gems** to attach gems to your project.
**Note**
If you chose **Code & Assets** gems, you have to build your project.

1. At a command-line prompt, go to the `lumberyard_version\dev\` directory.

1. To configure Lumberyard, enter the following command.

```
   lmbr_waf configure
```


1. Build the game project.
**Note**
In Lumberyard version 1.23, that first build of a new project can take a while. On higher-end systems it may run roughly an hour.

For more, see [Building Lumberyard projects](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/game-build-intro.md).

1. Close the Project Configurator.

1. Open Lumberyard Editor however you prefer:
   + Open Lumberyard Setup Assistant and, on the **Summary** page, click **Launch editor**
   + Launch `Editor.exe` from one of these directories:
     + For Visual Studio 2017: `lumberyard_version\dev\Bin64vc141`
     + For Visual Studio 2019: `lumberyard_version\dev\Bin64vc142`

------

Prerequisites: [owning Creating and Switching Game Projects context](project-templates.md).
