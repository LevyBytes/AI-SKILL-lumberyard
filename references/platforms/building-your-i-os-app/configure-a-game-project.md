# Building Your iOS App: Building Your iOS App, Step 1: Configure a Game Project, Step 2: Prepare Your Assets

<a id="source-building-your-ios-app"></a> <a id="source-building-your-ios-app-1"></a> <a id="source-step-1-configure-a-game-project"></a> <a id="source-step-2-prepare-your-assets"></a>

Get your build environment ready and produce an app that will run on an iOS device.

The steps required are:

1. [Configure a game project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-game-building.md#ios-configure-your-game-project).

1. [Prepare your assets](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-game-building.md#ios-prepare-your-assets).

1. [Configure the build system](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-game-building.md#ios-configure-the-build-system).

1. [Modify your user settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-game-building.md#ios-modify-your-user-settings).

1. [Run the Remote Shader Compiler](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-game-building.md#ios-run-the-remote-shader-compiler).

1. [Build code from the command line](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-game-building.md#ios-build-code-from-command-line).

### Step 1: Configure a Game Project

There are two ways to configure a game project:
+ Start from the [Samples Project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/sample-projects-levels-intro.md) in the `lumberyard_version\dev\` directory as the basis for your own game project.
+ Make a brand-new game project. For more information, see [Creating and Switching Game Projects](../../projects/creating-and-switching-game-projects/project-templates.md).

**To configure a game project**

1. On your Windows computer, navigate to the `lumberyard_version\dev\Tools\LmbrSetup\Mac\` directory and open the Project Configurator.

1. In the Project Configurator, do one of the following:
   + Select **SamplesProject** and then click **Set as default**. Follow the instructions for [switching game projects](../../projects/creating-and-switching-game-projects/command-line.md).
   + Click **Create new**. Follow the instructions for [creating a game project](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-projects.md).

1. If you created a new game project, do the following:

1. In the Project Configurator, select your game project name and then click **Set as default**.

1. In Lumberyard Editor, open your level and then press **Ctrl+E**. Doing so exports the levels you've built.

1. (Optional) Set system components and memory options for your game project. For more information, see [Configuring Advanced Settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/configurator-advanced.md).

### Step 2: Prepare Your Assets

Your app's data can be generated on either a Windows or a macOS computer. Going the Windows route means putting your Windows computer and iOS device on the same network. For more information, see the [Run the Remote Shader Compiler](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-game-building.md#ios-run-the-remote-shader-compiler) page.

**To prepare your assets**

1. Do the following to configure Asset Processor for iOS:

1. Navigate to the `lumberyard_version\dev\` directory.

1. Use your preferred text editor to open the `AssetProcessorPlatformConfig.ini` file.

1. Remove the preceding semicolon to uncomment `ios=enabled`.

```
      [[Platforms]
      ;pc=enabled
      ;es3=enabled
      ios=enabled
      ;osx_gl=enabled
```


1. Save the file.

1. Do the following to launch Asset Processor:

1. Navigate to the following directory:
      + On a Windows computer: `lumberyard_version\dev\Bin64vc141`
      + On a macOS computer: `lumberyard_version/dev/Bin64Mac/`

1. Double-click `AssetProcessor.exe`.

1. In Asset Processor, verify that the **Status** is **Idle**.
