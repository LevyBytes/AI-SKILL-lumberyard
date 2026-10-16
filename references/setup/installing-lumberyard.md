# Installing Lumberyard

<a id="source-installing-lumberyard-system-requirements-creating-the-river-entity-creating-the-road-entity-"></a> <a id="source-overview"></a> <a id="source-installing-lumberyard"></a> <a id="source-installing-lumberyard-1"></a> <a id="source-using-the-lumberyard-installer"></a> <a id="source-using-github-to-download-lumberyard"></a> <a id="source-lumberyard-directories-and-files"></a>

**Download the latest version of Lumberyard Installer**

Earlier Lumberyard releases and their assets are available too, from the Amazon Lumberyard Downloads page.

**Note**
Confirm first that your machine meets Lumberyard's hardware and software requirements. For more information, see System requirements.

**Topics**
+ Using the Lumberyard Installer
+ Using GitHub to Download Lumberyard
+ Lumberyard Directories and Files

### Using the Lumberyard Installer

When the Lumberyard Installer runs, it unpacks the Lumberyard files and plants desktop and Start menu shortcuts for each of these:
+ Lumberyard Setup Assistant
+ Project Configurator
+ Lumberyard Editor

Got an existing Lumberyard project you'd like to upgrade? See Upgrading Lumberyard.

**Note**
If extraction throws file errors about `AssetProcessor.exe`, `AssetProcessor_temp.exe`, or `CrySystem.dll`, check whether your antivirus has quarantined them. Add exceptions for the affected files if it has.

**To use the Lumberyard installer**

1. Go to your download directory and launch the Lumberyard Installer executable: `LumberyardInstaller.exe`

1. **(Optional)** To put the install somewhere else, click **Options**; otherwise it lands at the default location, `C:\Amazon`.

1. On the installer's **Welcome** page, click **Install**.
**Note**
On occasion the Lumberyard Installer hangs and won't move forward. The only fix known so far is to kill the installer from the Windows Task Manager, reboot, and start the installation over.

1. Work through the instructions to finish installing.

1. When you reach the **Installation Successfully Completed** page, click **Launch Lumberyard Setup Assistant** to pull in the required third-party software and SDKs. For more information, see Running Lumberyard Setup Assistant.

### Using GitHub to Download Lumberyard

Every Lumberyard release lives on its own branch in GitHub. To grab Lumberyard, head to the Amazon Lumberyard page on GitHub.

### Lumberyard Directories and Files

Once Lumberyard is installed, its root directory holds the folders and files below:
+ `dev`
  + `_WAF_` – Files for the Waf build system.
  + `Bin64` – Holds the Resource Compiler's binaries along with its config files.
  + `Bin64vc141` – Holds the Visual Studio 2017 binaries along with their config files.
  + `Bin64vc142` – Holds the Visual Studio 2019 binaries along with their config files.
  + `Code` – Where the source files and solution files live.
  + `Editor` – Editor assets.
  + `Engine` – Engine assets.
  + `Gems` – Optional systems and assets.
  + `MultiplayerSample` – A multiplayer sample project showing how the new component entity system is used to put together a multiplayer game. For more information, see Multiplayer Sample.
  + `ProjectTemplates` – The empty template's config files, libraries, and scripts.
  + `SamplesProject` – Sample project. For more information, see Samples Project.
  + `Tools` – Plugins and third-party tools.
  + `engineroot.txt` – A system file that Lumberyard Setup Assistant needs.
+ `3rdParty`
  + The third-party software you need to run or build Lumberyard
  + `3rdParty.txt` – A system file other third-party tools read to verify the directory.
