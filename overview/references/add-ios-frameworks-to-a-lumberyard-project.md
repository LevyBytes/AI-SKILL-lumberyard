# Add Ios Frameworks To A Lumberyard Project, Sharing Assets Between Windows And Macos, Creating A New Level, Creating Levels And Adding Environment Effects ...

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Add iOS Frameworks to a Lumberyard project; Sharing Assets Between Windows and macOS; Creating a New Level; Creating levels and adding environment effects; Create levels in Lumberyard; Deploy a Lumberyard multiplayer project's server on Linux; Creating Lumberyard Executables for Linux; Preparing the Amazon GameLift Package; Testing the Windows Client to Linux Server Connection; Managing Game Projects with Lmbr\.exe; Capabilities Commands; Gems Commands.

## Add iOS Frameworks to a Lumberyard project

### Add iOS Frameworks to a Lumberyard project

When you alter your core application on iOS, you might have to pull in bundled libraries for Darwin platforms known as [Frameworks]. A Framework is a versioned bundle of libraries plus their headers, packaged as one redistributable — the usual way to ship on Darwin-based platforms rather than as standalone `.dyld` libraries and header files. Building for iOS means these frameworks have to end up in your final application bundle and be code-signed alongside the rest of your binary. Since the headers ride along inside a Framework, you don't have to export them explicitly for the build system or your code to find them.

### Include frameworks in the launcher's `wscript`

This part of the guide takes you through setting up your project launcher's `wscript` to link and include Frameworks, as well as . Before going further, be sure you understand the general ideas behind Waf build scripts in Lumberyard. For more information, see [Waf Module Files (wscript)](waf-files-module-files-wscript.md).

1. Open the file `lumberyard_install_dir/dev/Code/LauncherUnified/wscript` in a text editor.

1.  Within the `package(pkg)` function, supply the **custom_frameworks** argument in your call to `pkg.package_game()`. That argument takes an array of paths to the frameworks you want included. Framework paths may be absolute or given relative to `lumberyard_install_dir/dev`.

```
   pkg.package_game(
           target            = '{}Launcher'.format(pkg.project),
           task_gen_name     = '{}ClientLauncher'.format(pkg.project),
           platforms         = ['appletv', 'darwin', 'ios'],
           client_only       = True,
           exclude_test      = True,
           custom_frameworks = [ path-to-framework-1, path-to-framework-2, ... ],
       )
   ```

1. Save and close the file.

1. Unless non-default framework locations also force you to adjust your `rpath` as the next section describes, build your project.

As the build runs, frameworks get copied into the `@executable_path/Frameworks` directory inside your application bundle.

### Add library search paths

When you've put Frameworks somewhere other than `@executable_path/Frameworks`, that directory has to be added to your project's `rpath`. iOS uses `rpath` data to locate dynamic libraries at runtime, so if your framework isn't a subdirectory of an `rpath` entry, your application can't load the framework library and may crash or hit other serious errors.

Follow these instructions to add an entry to your project's `rpath`.

1. Open the file `lumberyard_install_dir/dev/Code/LauncherUnified/wscript` in a text editor.

1.  Within the `build(bld)` function, add values to the `ios_rpath` argument in your call to `bld.CryLauncher()`. That argument takes an array of `rpath` values applied at runtime. Each `rpath` value should begin with `@executable_path`, which points at the root of the application bundle.

```
   bld.CryLauncher(
       # Common
       target              = 'ClientLauncher',
       file_list           = 'launcher.waf_files',
       pch                 = 'Launcher_precompiled.cpp',
       client_only         = True,
       exclude_test        = False,
       use                 = ['AzGameFramework'],
       includes            = [bld.Path('Code/CryEngine/CryCommon')],

# Platform Specific
       platform_roots      = [{'root': 'Platform', 'export_includes': False}],
       ios_rpath           = ['@executable_path/Frameworks', my-framework-directory, ...],

test_file_list      = ['launcher_test.waf_files'],
       test_use            = ['AzTest'],
       test_uselib         = ['GMOCK'],
       test_win_linkflags  = ['/SUBSYSTEM:CONSOLE']
   )
   ```
**Important**
Never strip out any values from this argument that you didn't put there yourself! Dropping any of the default `rpath` values will crash your application.

1. Save and close the file.

1. Rebuild your project.

## Sharing Assets Between Windows and macOS

### Sharing Assets Between Windows and macOS

Assets built on a Windows computer can be reused in an iOS build. That requires setting up sharing between your Windows and macOS computers.

**To set up your Windows computer for sharing assets**

1. On your Windows computer, navigate to the `lumberyard_version\dev\Cache\` directory.

1. Right-click the `Cache` directory and choose **Properties**.

1. In the **Properties** window, on the **Sharing** tab, click **Advanced Sharing**.

1. In the **Advanced Sharing** window, select the **Share this folder** check box.

1. (Optional) Click **Permissions** to grant access to particular groups or users. Add the users who will edit the files from a macOS computer.

1. Click **OK**.

**To set up your macOS computer for sharing assets**

1. On your macOS computer, rename any `Cache` directories. For example, rename to `Cache.old`.

1. In the Finder, choose **Go**, **Connect to Server**.

1. For **Server Address**, type: `smb://<IP address or DNS name of Windows computer>/Cache`

1. Click **Connect**.

1. (Optional) To have your macOS computer reconnect to this shared folder at startup, do the following:

1. Launch **System Preferences** and then choose **Users & Groups**, **Login Items**.

1. Click the **+** button to add a login item.

1. In the Finder, under **Shared**, select your Windows computer.

1. Select your shared `Cache` directory and then click **Add**.

1. In a Terminal window, navigate to the `lumberyard_version\dev\` directory.

1. To create a symbolic link to the shared `Cache` directory, type: `sudo ln -s /Volumes/Cache Cache`

1. If prompted, type your macOS password.

## Creating a New Level

### Creating a New Level

Building a game world begins by creating a level.

**To create a new level**

1. Within Lumberyard Editor, choose **File**, **New Level**, or use the **Control + N** shortcut.

1. When the **New Level** window appears, type a file name, choose a directory to save it in, and click **OK**.

1. In the **Generate Terrain Texture** window, pick the **Texture Dimensions** that set the texture tile resolution, then click **OK**.

## Creating levels and adding environment effects

### Creating levels and adding environment effects

A level — sometimes called a world or a map — is the space or region a player has access to while working through one discrete game objective. Although typically just one level is loaded at any given moment, most games string together several levels for the player to progress through or traverse. Within a level you can sort objects logically into multiple layers.

Lighting, terrain, water bodies, vegetation, sky, and weather effects all fall under the environment.

**Topics**
+ Creating a New Level
+ Creating Terrain
+ Blending Environment Probes
+ Working with Database Libraries
+ Adding Sky Effects
+ Adding Weather Effects
+ Adding Vegetation

## Create levels in Lumberyard

### Create levels in Lumberyard

Get to know the tools Lumberyard offers for designing and building levels. The material here walks through creating levels, mapping and texturing terrain, adding water bodies and other environmental elements, working with dynamic weather and sky effects, and placing vegetation throughout your environments.

**Topics**
+ Creating levels and adding environment effects
+ Dynamic vegetation

## Deploy a Lumberyard multiplayer project's server on Linux

### Deploy a Lumberyard multiplayer project's server on Linux

****

| --- |
| This feature is in preview release and is subject to change. |

Getting your Lumberyard project's server out to Linux begins on a Windows 10 machine, where you run the first build to produce the client executable plus the assets the server relies on. With that build done, gather the assets and code together for distribution, building, and hosting on your Linux server. The walkthrough here takes you through running the Windows 10 client build, moving the files over to your Linux host, and finally building the Linux server application.

At present Ubuntu 18.04 LTS is the sole officially supported Linux distribution. Confirm that your Linux host is on the right one by running the **lsb_release -a** command; output containing `Ubuntu 18.04` means you're set.

The steps here describe building the **MultiplayerSample** project bundled with Lumberyard. For your own project, adjust the scripts this topic references so they point at your project's name and contents instead.

### Bundle the assets and source on Windows

Standing up a Linux server for your project starts by building the assets on Windows and packaging them so they can be shipped to the server. Because that package carries every piece of source code and tooling needed to make a server build, there's no need to install Lumberyard on the Linux host.

**To package the assets and source on Windows**

1. Open a console and move into the `lumberyard_install\dev` directory.

1. Open `bootstrap.cfg` and set `sys_game_folder` to `MultiplayerSample`.

```
   sys_game_folder=MultiplayerSample
   ```

1.  Build the project's assets for the multiplayer server.

```
   BuildMultiplayerSample_Paks_PC_dedicated.bat
   ```

1.  Combine the packaged assets into one tape-archive (`.tar`) file to ship to a Linux host. Python is needed for this and ships with Lumberyard:

```
   Tools\Python\version\windows\python.exe Tools\LmbrSetup\Linux\archiver.py
   ```

The tool names its output from the current timestamp, writing it to `BinTemp\unix_archives\YYYY-MM-DD_HH-mm-ss.tar`
**Note**
The archive is uncompressed and rather large. Consider compressing it with LZMA, bzip2, or gzip before you send it off to a remote Linux host.

1.  Move the resulting archive across to your Linux host. SFTP, SCP, or whatever method you'd normally reach for all work. To copy to an Amazon EC2 instance over SCP, see Transfer files to your Linux instance using WinSCP.

On Windows 10, the Windows Subsystem for Linux (WSL) is an option for trying out a deployment. Microsoft's guides on installing WSL and initializing a distribution will get WSL ready. You can reach the file straight from the WSL mount points that map your Windows drives, which show up inside a WSL terminal under `/mnt/drive_letter`. So the dedicated server doesn't run slowly under WSL, copy the archive into WSL's own file system first.

### Compile the dedicated server on Linux

1.  Once the packaged assets and source have landed on your Linux host, unpack them so you can build the dedicated server.

```
   cd your_upload_path
   tar -xvf YYYY-MM-DD_HH-mm-ss.tar
   ```
**Note**
Should you have compressed your archive earlier, supply `tar` with a decompression flag:
Compressed with **LZMA**: **tar -xJvf *YYYY-MM-`DD_HH`-mm-ss*.tar.xz**
Compressed with **bzip2**: **tar -xyvf *YYYY-MM-`DD_HH`-mm-ss*.tar.bz2**
Compressed with **gzip**: **tar -xzvf *YYYY-MM-`DD_HH`-mm-ss*.tar.gz**

1. With the archive extracted, switch to the project's `dev` directory:

```
   cd MultiplayerSample/dev
   ```

1. Confirm the right dependencies are present on your Linux host and bring them up to date if necessary:

```
   sudo ./Tools/LmbrSetup/Linux/setup.sh
   ```

As it prepares your environment, this script may ask you to approve adding a package repository (PPA) or installing a package. To automate server setup, edit the script so no user prompts remain.

1. Set up the Lumberyard build environment shipped as part of the distribution:

```
   ./lmbr_waf.sh configure --3rdpartypath absolute_path_to_unarchive_location/MultiplayerSample/3rdParty \
       --bootstrap-tool-param "--enablecapability compileengine --enablecapability compilegame" \
       --update-settings True
   ```

1. Open the `MultiplayerSample_pc_Paks_Dedicated/system_linux_pc.cfg` file and set `log_RemoteConsoleAllowedAddresses` to a comma-separated list of the IP addresses your Windows clients will connect from.

1. (For non-release builds only) Build the builder assistant tool binaries.

```
   ./lmbr_waf.sh --3rdpartypath absolute_path_to_unarchive_location/3rdParty/ build_linux_x64_profile -p host_tools
   ```

1.  Build the dedicated server:

```
   ./lmbr_waf.sh --3rdpartypath absolute_path_to_unarchive_location/MultiplayerSample/3rdParty \
       build_linux_x64_profile_dedicated -p game_and_engine
   ```
**Note**
For a different build flavor, such as debug or release, swap *profile* for the build type you want. The full set of Linux server build types is listed in Waf Commands and Options.

## Creating Lumberyard Executables for Linux

### Creating Lumberyard Executables for Linux

****

| --- |
| This feature is in preview release and is subject to change. |

With Lumberyard you can compile a Windows client for a multiplayer project and have it connect to a Linux dedicated server. For the Windows client to behave correctly against a Linux dedicated server, you have to complete the following:
+ Compile the assets on a Windows computer
+ Compile the server executable for use on a Linux computer
+ Compile a Windows client to use to connect to the Linux server

After these tasks are done, you're free to deploy assets to either a Linux server or a Windows client.

**Topics**
+ Prerequisites
+ Deploy a Lumberyard multiplayer project's server on Linux
+ Testing the Windows Client to Linux Server Connection
+ Preparing the Amazon GameLift Package

### Prerequisites

Building Lumberyard executables for Linux calls for the following:
+ A Windows 10 Lumberyard install set up to compile both your project and the Lumberyard engine.
+ A machine running Ubuntu Bionic (18.04 LTS) on which you hold superuser access and have at least 50Gb of free disk space. That can be a native host, Windows Subsystem for Linux (WSL), or a virtual machine. For guidance on hosting an Ubuntu instance on Amazon Elastic Compute Cloud, see Getting started with Amazon EC2 Linux Instances. When creating an Amazon EC2 instance, choose **Ubuntu 18.04 LTS** for the image and **x86_64** for the architecture so that Lumberyard is supported.

**Important**
Starting in Lumberyard version 1.23, enabling the EMotionFX Gem on Linux means you must also install `libxmu` to run the Linux Dedicated Server. Install `libxmu` with this command:
 `apt install libxmu6`

## Preparing the Amazon GameLift Package

### Preparing the Amazon GameLift Package

****

| --- |
| This feature is in preview release and is subject to change. |

Lumberyard can bundle and distribute your dedicated Linux servers across Amazon GameLift. Bringing your Lumberyard game together with GameLift means enabling the GameLift Gem and using the GameLift C++ SDK API to set up both your game server and client so they handle server sessions and client-application connections.

The remainder of this topic shows you how to get ready to build your GameLift package and carry out a basic deployment.

### Prerequisites

Finish the items below before you package and push your GameLift server.
+ Configure your AWS account for the GameLift service by following the GameLift - Setting Up instructions.
+ Put the AWS CLI on your Linux server, following the AWS CLI install instructions for Linux.
+ Build and run a trial deployment of your game server on a standalone Linux machine.
+ (Optional) Test client/server connectivity.

### Prepare the GameLift package

What follows shows you how to package the **MultiplayerSample** project for a trial deployment to GameLift. Once you're set to deploy your own game, modify the `MultiplayerSample_CreateGameLiftPackage.sh` script so it uses your project and its asset bundles.

1. On your Linux server, run the packaging script.

```
   ./MultiplayerSample_CreateGameLiftPackage.sh
   ```

1. Push your GameLift package up to AWS with the AWS CLI.

```
   aws gamelift upload-build --operating-system AMAZON_LINUX \
       --build-root "./GameLiftPackageLinux" \
       --name "your package name" \
       --build-version "your build version" \
       --region us-west-2
   ```
**Note**
To host your servers in another AWS Region, swap the `us-west-2` argument for the matching region identifier.

### Next steps

With your server package now uploaded to AWS, the following steps will get your game deployed across GameLift and set up more advanced configuration.
+ Set up a deployment fleet
+ Configure region-based queuing
+ Examine metrics and data
+ Secure your GameLift servers

## Testing the Windows Client to Linux Server Connection

### Testing the Windows Client to Linux Server Connection

****

| --- |
| This feature is in preview release and is subject to change. |

Once you've built the Windows client and Linux server, give the connection a test to confirm it all runs smoothly. This topic walks through launching your server, gathering connection details, using the remote console on Windows to manage the link, and joining your game client to the server.

### Prerequisites

Work through the tasks below to test your server setup.
+ Finish the steps in Deploy a Lumberyard multiplayer project's server on Linux.
+ Obtain the *public* IP address (not the DNS name) of your Linux server.
+ Obtain the *public* IP address of your client machine.
+  Permit outbound TCP connections from Windows 10 to your Linux server on port `4600`, plus outbound UDP connections on port `33435`. If configuring Windows firewall for outbound connections is new to you, refer to the Microsoft Windows Firewall documentation.
+  Permit inbound TCP connections on Linux on port `4600`, plus inbound UDP connections on port `33435`. On an Amazon EC2 instance, follow the instructions for Authorizing inbound traffic on Linux. For your own standalone Linux server or Windows Subsystem for Linux (WSL), check your distribution's documentation on opening the firewall for the client connection.

**Important**
 Your network may bring other factors into play that need extra setup — a corporate firewall, proxy, or VPN, say — which you should go over with your system administrator while preparing to test.

### Start the server

With the server configured to take connections, launch the dedicated server before you start the client.

**To start the server**

1. In a terminal, move into the `absolute_path_to_unarchive_location/dev/BinLinux64.Dedicated` directory.

1.  Copy over the resources you built on Windows into the build directory. For everything to work, the working directory you start the server from has to hold the project's configuration information along with the `multiplayersample` directory that contains the `.pak` asset bundles.

```
   cp -r ../MultiplayerSample_pc_Paks_Dedicated/* ./
   ```

1.  Verify the correct project is bootstrapped. Edit the `absolute_path_to_unarchive_location/dev/BinLinux64.Dedicated/bootstrap.cfg` file so that `sys_game_folder` reads `MultiplayerSample`.

```
   sys_game_folder=MultiplayerSample
   ```
**Note**
 You may notice `^M` at the end of each line in `bootstrap.cfg`. That means the file uses Windows-style rather than Linux-style line endings. It has no bearing on whether the Lumberyard dedicated server can load the bootstrap file, and you don't need to preserve the line-ending style when editing it.

1. Start the server.

```
   ./MultiplayerSampleLauncher_Server
   ```

### Configure the server remotely

With the server up, open the remote console and configure the server to begin hosting a game session.

1. Open the Remote Console on your Windows 10 machine; you'll find it at `lumberyard_install_dir\dev\Tools\RemoteConsole\RemoteConsole.exe`.

1. Inside the Remote Console, choose **Targets > PC**, then change the **Targets > Custom IP** setting to your Linux server's IP address.
![[The upper half of the Remote Console window. The menu bar displays the tabs "Tools","Toggles", "Sliders", "Targets", "Generic", "WF1", "MacrosOther", "GamePlays", "Maps". The "Targets" menu is surrounded by a red box. The Targets dropdown lists platforms "PC", "Xenia", "Provo" followed by a text input field for "Custom IP". The "PC" dropdown item is surrounded by a red box. The "Custom IP" text input field is surrounded by a red box.]]

A successful connection to the dedicated server shows a green status light and the word **Connected** at the lower right of the window. Check that the IP address and port shown at the lower left line up with your server's location. Should a client instance already be running, the remote console tries to connect to that one first.
![[The status bar for the Remote Console Window. On the far left is the text "Target: PC" followed by an obfuscated host and the port "4600". On the far right is "Status:", a green circle indicator, and the word "Connected".]]

1. Using the command line at the bottom of the window, issue commands to the server to begin the multiplayer session and load a map.

```
   mphost
   map multiplayersample
   ```

1. Close the remote console.

### Connect from the client to the server

Launch the game client and join the multiplayer session.

1. Edit the `lumberyard_install_dir\dev\bootstrap.cfg` file and set `connect_to_remote` to `1`.

```
   connect_to_remote=1
   ```

1. Launch the client.
   + For Visual Studio 2017: `lumberyard_install_dir\dev\Bin64vc141\`
   + For Visual Studio 2019: `lumberyard_install_dir\dev\Bin64vc142\`

1. In the client, hit the ``` (grave) key to bring up the console and type the command `mpjoin server_ip_address.`

A successful connection to the game server leaves a game session running in your client. Run other clients through these same steps to keep testing with several players at once!

## Managing Game Projects with Lmbr\.exe

### Managing Game Projects with Lmbr.exe

****

| --- |
| This feature is in preview release and is subject to change. |

`Lmbr.exe` is a command-line tool for handling capabilities, game projects, and Gems.

**To find the `Lmbr.exe` file**

1. Go to one of these directories:
   + For Visual Studio 2017: `lumberyard_version\dev\Bin64vc141`
   + For Visual Studio 2019: `lumberyard_version\dev\Bin64vc142`

1. From a command line prompt, run the command below to view the commands available to you.

```
   lmbr -help
   ```

A list of the commands you can run is displayed.
![[Lmbr.exe help commands.]]

`-help` works on the other commands too. For instance, the following commands surface more detail about Lumberyard capabilities:

```
lmbr capabilities -help
```

```
lmbr capabilities list -help
```

**Topics**
+ Projects Commands
+ Gems Commands
+ Capabilities Commands
+ ThirdPartySDKs Commands
+ Packages Commands

## Capabilities Commands

### Capabilities Commands

The commands below let you create and adjust Lumberyard capabilities.

**list**
Shows every Lumberyard capability.

```
lmbr capabilities list
```

**create**
Makes a new Lumberyard capability. Supply the ID, description, and tooltip.

```
lmbr capabilities create new_capability_name "This is the description." "This is the tooltip."
```
These extra arguments are also available:
+ `-help (bool)`: Shows help text for the commands and options on offer.
+ `-tag (list)`: String tags tied to the capability.
+ `-default (bool)`: True when the capability is a default; otherwise false.
+ `-enable (bool)`: True to switch the capability on immediately.

**disable**
Turns off a Lumberyard capability.

```
lmbr capabilities disable lumberyard_capability
```

**enable**
Turns on a Lumberyard capability.

```
lmbr capabilities enable lumberyard_capability
```

**istagset**
Checks whether the tag is set among the enabled capabilities.

```
lmbr capabilities istagset tag_of_capability_to_check
```

## Gems Commands

### Gems Commands

The commands below let you make gems and adjust how a project uses them.

**list**
Shows every gem that's installed or enabled in the named project.

```
lmbr gems list (-project project_name)
```

**disable**
Switches off the named gem in the named project. With `-disable-deps` supplied, that gem's dependencies are switched off as well.

```
lmbr gems disable project_name gem_name (-disable-deps)
```

**enable**
Switches on the named gem in the named project. A given version is used if specified; otherwise the newest installed version is.

```
lmbr gems enable project_name gem_name  (-version version)
```

**create**
Builds a gem under the name you give. Any `id` or `version` you supply is applied. Leaving out `-out-folder` means `name` is used instead.

```
lmbr gems create gem_name (-version version) (-out-folder gems\relative_folder)
```
