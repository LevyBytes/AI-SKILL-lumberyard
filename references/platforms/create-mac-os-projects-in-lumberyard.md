# Create macOS projects in Lumberyard: Create macOS projects in Lumberyard, Prerequisites, Setting Up Your Mac

<a id="source-create-macos-projects-in-lumberyard"></a> <a id="source-create-macos-projects-in-lumberyard-1"></a> <a id="source-prerequisites"></a> <a id="source-setting-up-your-mac"></a>

This feature is in preview release and is subject to change.

Lumberyard can build macOS applications. It bundles four macOS-supported sample projects you can study to learn how to build macOS game assets with the Asset Processor, compile shaders through the remote shader compiler, and build and deploy macOS applications using the Lumberyard build tools.

**Topics**
+ [Prerequisites](create-mac-os-projects-in-lumberyard.md#source-prerequisites)
+ [Setting Up Your Mac](create-mac-os-projects-in-lumberyard.md)
+ [Building macOS Games](building-mac-os-games.md)
+ [Building Game Assets for macOS Games](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/osx-assets-building.md)
+ [Building Shaders for macOS Games](building-shaders-for-mac-os-games.md)
+ [Running macOS Games](running-mac-os-games.md)
+ [macOS Debugging and Troubleshooting](mac-os-debugging-and-troubleshooting.md)
+ [Creating a Project for Your macOS Games](creating-a-project-for-your-mac-os-games.md)

### Prerequisites

To build for macOS or iOS, Lumberyard needs the following present on your Mac:
+ [Lumberyard Mac Support Files]
+ [Xcode 11] or later
+ macOS Mojave or later

**Note**
Editing levels in Lumberyard Editor requires Windows 10. You need access to a PC running Lumberyard, plus the ability to move around and run commands from Terminal on your Mac.

### Setting Up Your Mac

Once Lumberyard is downloaded and extracted on your Mac, run Lumberyard Setup Assistant to install the third-party software needed to run the game and compile the game code, engine, and asset pipeline.

**To run Lumberyard Setup Assistant**

1. Go to the directory where you extracted Lumberyard, navigate into the `/dev/Tools/LmbrSetup/Mac` directory, and run `SetupAssistant`.

1. Confirm that the engine root path is right.

1. On the **Get started** page, choose the following and then click **Next**:
   + **Run your game project**
   + **Compile the game code**
   + **Compile the engine and asset pipeline**
   + **Compile the Lumberyard Editor and tools**
**Note**
macOS does not support Lumberyard Editor. Picking this option only enables building the asset processor and resource compiler.
   + **Compile for iOS devices**
   + (Optional) **Compile for Android devices**
**Note**
Choose this option when you are targeting Android devices. Doing so requires the Android SDK to be installed on your Mac.

1. Work through the onscreen instructions to finish installing whatever third-party software or SDKs you need. For more information about using Lumberyard Setup Assistant, see [Using Lumberyard Setup Assistant to Set Up Your Development Environment](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/lumberyard-launcher-intro.md).

1. Open a command line window and go to your Lumberyard `dev` directory.

1. To set up the build system, run the following command: `sh lmbr_waf.sh configure`

1. From the Finder, open the `user_settings.options` file (found in the `/lumberyard/dev/_WAF_/` directory).

1. Confirm **enabled_game_projects** points at your game project — SamplesProject, for example. If **enabled_game_projects** is wrong, fix and save the `user_settings.options` file, then rerun the `configure` command (`sh lmbr_waf.sh configure`).
