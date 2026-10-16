# Installing the Project N\.E\.M\.O\. Sample

<a id="source-installing-the-project-nemo-sample"></a> <a id="source-installing-the-project-nemo-sample-1"></a> <a id="source-step-1-install-and-configure-lumberyard"></a> <a id="source-step-2-download-configure-and-build-the-project"></a>

Project N.E.M.O (Nautical Emergency Maneuvers and Operations) is a finished sample level built to demonstrate several headline Script Canvas features. In it, the player pilots a mini sub on a brief underwater run, threading past obstacles while grabbing pickups. Submarine controls, the behavior of mines and squids, the HUD, pickups, world-space UI, and the end-of-game logic are all driven through Script Canvas and script events.

Getting the sample running takes two passes: first install and set up Lumberyard, then fetch, configure, and compile the project.

### Step 1: Install and Configure Lumberyard

The steps below cover installing Lumberyard and preparing it for the Project N.E.M.O. sample level. Already have Lumberyard installed? Skip ahead to step 2 for the configuration.

**To install and configure Lumberyard for the Project N.E.M.O. sample level**

1. [Download] the Lumberyard installer and run it.

1. Do one of the following:
   + Installing fresh? Click **Launch Lumberyard Setup Assistant**.
   + Already installed? Open the **Lumberyard Setup Assistant** icon on your desktop.

1. Click **Customize**.

1. Within **Lumberyard Setup Assistant**, confirm that both **Run your game project** and **Run the Lumberyard Editor and tools** are checked.

1. Check **Compile the game code** along with **Compile the engine and asset pipeline**.

1. Pick the Visual Studio release you intend to use under **Visual Studio Version**.

1. Click **Install required SDKs**.

1. Under **Required SDKs**, click **Install all**.

1. Once every required SDK is in place, close **Lumberyard Setup Assistant**.

### Step 2: Download, Configure, and Build the Project

With Lumberyard ready, move on to fetching, configuring, and compiling the sample project.

**To download, configure, and build the Project N.E.M.O. sample level**

1. Grab the [NEMO.zip] file.

1. From the `.zip` file, unpack the `NEMO` and `Engine` folders into the `lumberyard_version\dev\` directory.

1. On your desktop, click the **Project Configurator** icon.

1. Inside Project Configurator, pick the **NEMO** project, then click **Set as default**.

1. Close **Project Configurator**.

1. Open a command window in the `lumberyard_version\dev\` directory and execute:

```
   lmbr_waf configure
```

1. Run whichever of the following matches your Visual Studio release.

```
   lmbr_waf build_win_x64_vs2017_profile -p game_and_engine
```
**Note**
Expect the build to take a while.

The Project N.E.M.O. sample level is now in place. To read more about the sample and its use of Script Canvas, visit the [Amazon Game Tech Blog].
