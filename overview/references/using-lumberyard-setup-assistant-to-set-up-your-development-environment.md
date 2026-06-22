# Using Lumberyard Setup Assistant To Set Up Your Development Environment, Running Lumberyard Setup Assistant, Working With Lumberyard Projects, Supported Platforms ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Using Lumberyard Setup Assistant to Set Up Your Development Environment; Running Lumberyard Setup Assistant; Working with Lumberyard projects; Supported platforms; Upgrading Lumberyard; Displacement Maps and Tessellation.

## Using Lumberyard Setup Assistant to Set Up Your Development Environment

### Using Lumberyard Setup Assistant to Set Up Your Development Environment

Run the Lumberyard Setup Assistant application to confirm that the third-party software Lumberyard depends on is installed.

Lumberyard Setup Assistant brings these advantages:
+ Confirms the required runtime software is in place
+ Confirms the required SDKs sit in the source tree
+ Supplies plugins for certain detected programs
+ Checks registry settings, paths, and libraries

Make a habit of running this application now and then, and after any change to your environment, so settings and paths get validated and repaired. A configuration file also lets you customize the application to slot neatly into your particular directory structure.

**Note**
Some third-party software may call for a license. Review the terms of service before you install it.

**Prerequisites**
+ Lumberyard Setup Assistant runs on the Windows operating system.
+ A few options need Microsoft Visual Studio installed. For more information, see System requirements.

**Topics**
+ [Running Lumberyard Setup Assistant](lumberyard-launcher-using.md)
+ [Using Lumberyard Setup Assistant Batch](lumberyard-launcher-batch-using.md)
+ [Customizing Lumberyard Setup Assistant](lumberyard-launcher-customizing.md)

## Running Lumberyard Setup Assistant

### Running Lumberyard Setup Assistant

**Note**
Confirm the following before you run Lumberyard Setup Assistant:
`3rdParty.txt` file appears in the `lumberyard_version\3rdParty` directory
`engineroot.txt` appears in the `lumberyard_version\dev` directory
Without these files, Lumberyard Setup Assistant cannot correctly detect third-party software and SDKs.

**To use Lumberyard Setup Assistant**

1. Launch Lumberyard Setup Assistant however you like:
   + From the desktop, double-click the **Setup Assistant** icon
   + Go to the `lumberyard_version\dev\Tools\LmbrSetup\Win` directory and double-click `SetupAssistant.exe`

1. Within the **Custom Install** box, click **Customize**.

1. Confirm that the engine root path is right.

1. On the **Get started** page, pick what you intend to do:
   + **Run your game project**
   + **Run the Lumberyard Editor and tools** – Use Lumberyard Editor to create a game
   + **Compile the game code*** – Compile the game code to include any changes that you have made
   + **Compile the engine and asset pipeline*** – Compile the engine code and asset pipeline to include any changes that you have made
   + **Compile the Lumberyard Editor and tools*** – Compile Lumberyard tools to include any changes that you have made
   + **Compile for Android devices***
   + **Setup for Linux Dedicated Server***
**Note**
From Lumberyard version 1.23 onward, creating new projects requires that you select the options below:
**Run your game project**
**Run the Lumberyard Editor and tools** – Use Lumberyard Editor to create a game
**Compile the game code*** – Compile the game code to include any changes that you have made
**Compile the engine and asset pipeline*** – Compile the engine code and asset pipeline to include any changes that you have made
**Compile the Lumberyard Editor and tools*** – Compile Lumberyard tools to include any changes that you have made
*Choosing any of these options may oblige you to take extra steps, such as installing Microsoft Visual Studio. When that's the case, the steps appear on the **Install software** and **Required SDKs** pages. Follow Lumberyard Setup Assistant's prompts to fetch any missing software and third-party SDKs.

These capabilities can also be created, enabled, and disabled from the command line. For more information, see Using Lumberyard Setup Assistant Batch and Lmbr.exe.

1. Select **Visual Studio 2017** or **Visual Studio 2019**.
**Note**
We suggest selecting just *one* Visual Studio version — the one you'll compile your projects with. Enable both and you'll be prompted to pick a compiler whenever you rebuild your project in Project Configurator.
**Note**
Choosing a Visual Studio version here enables it as a build platform and allows a Visual Studio solution to be generated for that version. For more on the build settings specific to Visual Studio, see Waf User Options and Settings.
**Note**
For more on installing and configuring Visual Studio for Lumberyard, see Developer tools.

1. Click **Next**.

1. Work through the instructions on each page.

1. After the software and SDKs are installed, the **Summary** page reports on your Lumberyard environment. From there, choosing **Launch Editor** opens the Lumberyard Editor. To pick an existing project or start a fresh one, choose **Configure project**, which opens Project Configurator. For more on configuring your project, see Creating Lumberyard projects.

## Working with Lumberyard projects

### Working with Lumberyard projects

### Working with projects in Lumberyard

Get to know the ins and outs of creating, configuring, managing, and building Lumberyard game projects, plus the sample projects that come with your installation.

**In this section:**

| Topic Area | Description |
| --- | --- |
| [Create a project](configurator-intro.md) | Walks you through creating and configuring a new Lumberyard game project with Waf. |
| [Manage a project with lmbr.exe](lmbr-exe.md) | Walks you through handling the configuration and details of your Lumberyard game project. |
| [Build a project](game-build-intro.md) | Walks you through building your Lumberyard game project with Waf. |
| [Sample projects and levels](sample-projects-levels-intro.md) | Introduces the sample game projects bundled with the Lumberyard installation, and points you to examples that speed up your grasp of Lumberyard and your own game's development. |

## Supported platforms

### Supported platforms

With Lumberyard you can develop games for these platforms:
+ Microsoft Windows PC
+ Android
+ iOS
+ macOS
+ PlayStation
+ Xbox
+ Linux (dedicated server only)

A handful of platforms carry extra requirements.
+ For console support, see the Developing Games for Xbox One and PlayStation Partners portals.
+ For mobile devices, see Developing for Android and iOS with Lumberyard.
+ For macOS, see Create macOS projects in Lumberyard.
+ For Linux dedicated servers, see Creating Lumberyard Executables for Linux.

## Upgrading Lumberyard

### Upgrading Lumberyard

Already have a version of Lumberyard installed? You can upgrade in several ways:
+ Upgrade Lumberyard with an existing version in source control
+ Upgrade Lumberyard without an existing version in source control
+ Upgrade Lumberyard without source control

Source control is our recommendation: among other perks like revision history, it lets you tie the installed Lumberyard versions to the changes you make in your projects.

**Note**
As you weigh source control options, bear in mind that Lumberyard ships plugins and tools built for Perforce.

**Topics**
+ [Upgrading Lumberyard with an Existing Version in Source Control](#lumberyard-upgrading-version-source-control)
+ [Upgrading Lumberyard without an Existing Version in Source Control](#lumberyard-upgrading-version-no-source-control)
+ [Upgrading Lumberyard without Source Control](#lumberyard-upgrading-new-no-source-control)
+ [Upgrading Your Game Projects](#lumberyard-upgrading-game-projects)
+ [Files to Exclude When Upgrading Lumberyard](lumberyard-upgrading-excluded-files.md)

**To set up Lumberyard in source control**

1. Download and install Lumberyard. For details, see Installing Lumberyard.

1. Commit a pristine, untouched copy of Lumberyard into source control. For which file types to ignore, see Files to Exclude When Upgrading Lumberyard. For the Lumberyard directory structure, see Installing Lumberyard.

1. In source control, branch off the pristine Lumberyard branch to create a development branch.

1. Confine your changes to the new development branch.

### Upgrading Lumberyard with an Existing Version in Source Control

Before you start upgrading, commit the previous pristine Lumberyard version into source control.

**To upgrade Lumberyard with an existing version in source control**

1. In Windows Explorer, find the directory where you installed the previous pristine Lumberyard version. Empty that directory's contents to pull the files out of source control.

1. Download and install the new Lumberyard version into the now-empty directory, keeping the directory structure identical to the previous version.

1. With source control, reconcile the files in the directory against those in the pristine Lumberyard branch. In Perforce, for example, click **Actions**, **Reconcile Offline Work**.

1. Locally compile and try out the reconciled version to make sure it functions.

1. Submit the reconciled version into the pristine Lumberyard branch as Lumberyard's new version.

1. Integrate the refreshed, pristine Lumberyard branch into your development branch.

### Upgrading Lumberyard without an Existing Version in Source Control

The steps below ready your source control to upgrade Lumberyard.

**To upgrade Lumberyard without an existing version in source control**

1. Commit into source control the pristine Lumberyard version you used to create your game project.

1. Branch off the pristine Lumberyard branch to create a development branch.

1. In Windows Explorer, find the directory of the new development branch and empty its contents.

1. Copy the files from your existing game project into the empty directory.

1. With source control, reconcile the files in the development branch directory against those in source control. Accept your changes.

1. Work through the steps in Upgrading Lumberyard with an Existing Version in Source Control.

### Upgrading Lumberyard without Source Control

You can upgrade Lumberyard with no source control at all, though we advise against this approach.

**To upgrade Lumberyard without source control**

1. Download and install the newest Lumberyard version to a spot that won't overwrite any earlier versions. For details, see Installing Lumberyard.

1. Use Lumberyard Setup Assistant to install the third-party software and SDKs Lumberyard needs. For details, see Running Lumberyard Setup Assistant.

1. Configure and compile the Samples Project to put your build environment to the test.

### Upgrading Your Game Projects

With Lumberyard upgraded, you can move on to upgrading each of your game projects.

**To upgrade your game project**

1. Copy your project's code (in the `lumberyard_version\dev\Code\project_name` directory) and its game folder (in the `lumberyard_version\dev\project_name` directory) into the new Lumberyard directory.

1. Create a `project.json` file for your project containing the following:

```
   {
       "project_name": "project_name",
       "product_name": "project_name",
       "executable_name": "project_nameLauncher",
       "code_folder": "Code/project_name",
       "modules" : ["project_name"]
   }
   ```

Swap every occurrence of *project_name* for your project's name.

For instance, if your project were named MyProject, the `project.json` file would read:

```
   {
       "project_name": "MyProject",
       "product_name": "MyProject",
       "executable_name": "MyProjectLauncher",
       "code_folder": "Code/MyProject",
       "modules" : ["MyProject"]
   }
   ```

1. Save the `project.json` file into the `lumberyard_version\dev\project_name` directory.

1. Run the Project Configurator (in the `lumberyard_version\dev\Bin64` directory) and set your game project as the default. Close the Project Configurator when you're done.

1. Edit the `wscript` file (in the `lumberyard_version\dev\Code\project_name\Game` directory) so that the includes beneath `#Common` look like this:

```
   #==============================
   # Common
   #==============================
           includes    = [ '.' ,
                           bld.Path('Code/CryEngine/CryCommon'),
                           bld.Path('Code/CryEngine/CryAction')],
   ```

1. From a command line window, go to the new `dev` directory and run the build command matching your Visual Studio version:

```
   lmbr_waf build_win_x64_vs2017_profile -p all
   ```

## Displacement Maps and Tessellation

### Displacement Maps and Tessellation

Displacement mapping shifts an object's real surface geometry to give it more depth and detail than bump mapping, offset bump mapping, or parallax occlusion mapping (POM) can, since those techniques merely "fake" surface detail. How displacement mapping looks depends on how far the camera sits from the object.

Displacement mapping relies on a texture map called the height map to set how far each vertex is displaced. This value is a scalar displacement kept in the alpha channel of a `_displ` texture file.

For displacement mapping to behave correctly, your object also needs tessellation applied; otherwise there isn't enough geometry to push around. Tessellation grows the geometry count by splitting polygons into smaller polygons ahead of the displacement.

**Topics**
+ [Displacement Mapping Best Practices](mat-maps-displacement-best-practices.md)
+ [Setting Displacement Mapping Parameters](mat-maps-displacement-params.md)
+ [Tessellation](mat-maps-displacement-tessellation-intro.md)
