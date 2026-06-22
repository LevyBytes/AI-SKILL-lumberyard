# Ios Support, Quick Start Running The Samples Project On Ios Devices, Using Virtual File System With Ios, Legal ...

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: iOS Support; Quick Start: Running the Samples Project on iOS Devices; Using Virtual File System with iOS; Legal; Using Keyboard Shortcuts; Lumberyard Redistributables; Universal Remote Console; Material ID Mapping in Autodesk 3ds Max.

## iOS Support

### iOS Support

Lumberyard lets you build applications for [iOS devices](mobile-support-intro.md). This section's topics walk you through generating assets your app can load and through building and debugging code. You'll also see the different app types you can produce for development or for public release.

Lumberyard bundles four iOS-supported sample projects you can study to learn how to build assets for iOS games with Asset Processor, compile shaders with the remote shader compiler, and build and deploy iOS apps using the Lumberyard build tools. For more information, see [Using Lumberyard sample projects and levels](sample-projects-levels-intro.md).

Lumberyard has the following minimum requirements for iOS:

****

| --- |--- |
| CPU | ARM v8 or newer |
| GPU | A8 or newerSupports Metal |
| OS | iOS 13 or newer |
| Example devices | iPhone 6 and newer |

### Prerequisites

To build apps for iOS devices, you must have the following:
+ [Xcode 11] or later
+ iOS 13 SDK or later
+ [Lumberyard Mac Support Files]
+ Lumberyard installed on a Windows computer
+ Lumberyard installed on a macOS computer
+ Familiarity with Lumberyard Editor, the Shader Compiler, and Asset Processor
+ Ability to build from a command line tool
+ Previously built the macOS code and optionally the PC code

To prepare your environment, run the Lumberyard Setup Assistant (found in the `lumberyard_version\dev\Tools\LmbrSetup\Mac` directory) and select the following:
+ **Compile the game code**
+ **Compile the engine and asset pipeline**
+ **Compile the Lumberyard Editor and tools**
+ **Compile for iOS devices**

The Setup Assistant then installs the third-party software and SDKs you'll need.

### Lumberyard Binaries

As it installs, Lumberyard sets up these directories for its binaries:

**Mac**
+ `BinMac64`

**PC**
+ `Bin64vc141` (for binaries generated with Visual Studio 2017)

### Anatomy of a Lumberyard iOS App

The Lumberyard build system can turn out these kinds of applications:
+ Development app
+ VFS app
+ Release app

**Note**
At present, Lumberyard Editor runs on Windows only. Export each level of your game project before running Asset Processor on your assets.

### Development App

A Development app is what you'll lean on through most of your development cycle. For shaders to be compiled into a format the iOS device understands, the app has to connect to the Remote Shader Compiler. That connection runs over WiFi or through Asset Processor. Asset Processor produces the Development app executable along with its assets, which may be loose files or PAK files.

![[The Development app contains the Lumberyard executable and assets.]]

![[The Development app connects to the remote shader compiler.]]

### VFS App

The VFS app pairs with the Virtual Filing System (VFS). It resembles a Development app but additionally carries the `bootstrap.cfg` and `game.xml` configuration files in your build. Once it reads those files, the app reaches out to your macOS or Windows machine and pulls its assets from the local `Cache` directory. That lets you iterate on content and watch the changes appear on your device in real time.

Here too the app has to connect to the Remote Shader Compiler so shaders compile into a format the iOS device reads. The connection runs over WiFi or through Asset Processor at startup. Optionally, you can route Remote Compiler traffic through Asset Processor.

![[The Virtual Filing System (VFS) app contains the Lumberyard executable, bootstrap.cfg file, and the game.xml file.]]

![[The VFS app connects to the Asset Processor on startup.]]

### Release App

A Release app carries the executable plus all the binaries and assets your app requires to run. Its assets and shaders have to be PAK files, since the app won't reach the Remote Shader Compiler or Asset Processor.

![[The Release app contains the Lumberyard binaries, asset .pak files, and shader .pak files.]]

**Topics**
+ [Prerequisites](#ios-prerequisites)
+ [Lumberyard Binaries](#ios-support-lumberyard-binaries)
+ [Anatomy of a Lumberyard iOS App](#ios-support-lumberyard-ios-app-anatomy)
+ [Quick Start: Running the Samples Project on iOS Devices](ios-quick-start.md)
+ [Building Your iOS App](ios-game-building.md)
+ [Creating a Release App](ios-creating-release-app.md)
+ [Using Virtual File System with iOS](ios-virtual-file-system.md)
+ [Universal Remote Console](lumberyard-remote-console.md)
+ [Sharing Assets Between Windows and macOS](ios-sharing-assets-between-mac-pc.md)
+ [Add iOS Frameworks to a Lumberyard project](ios-custom-frameworks.md)
+ [iOS Debugging and Troubleshooting](ios-debugging-troubleshooting.md)

## Quick Start: Running the Samples Project on iOS Devices

### Quick Start: Running the Samples Project on iOS Devices

This quick start walks you through running the [Samples Project](sample-project-samples.md) on your iOS device from a macOS computer.

The topic takes for granted that you already have:
+ Xcode installed on your macOS computer
+ Lumberyard installed on your macOS computer
+ An iOS device connected to your computer with a USB cable
+ Lumberyard installed on a Windows computer
+ Remote Shader Compiler running on your Windows or macOS computer

For more information about creating iOS apps, see [iOS Support](ios-intro.md).

**To run the Samples Project on an iOS device**

1. Use Lumberyard Setup Assistant to install the required third-party software and SDKs for iOS.

1. On your macOS computer, navigate to the `lumberyard_version\dev\Tools\LmbrSetup\Mac\` directory and double-click `SetupAssistant.exe`.

1. If a **Custom Install** box appears, click **Customize** and then confirm the engine root path is right.

1. On the **Get Started** page, select the following:
      + **Run your game project**
      + **Run the Lumberyard Editor and tools**
      + **Compile the game code**
      + **Compile the engine and asset pipeline**
      + **Compile the Lumberyard Editor and tools**
      + **Compile for iOS devices**

1. Work through the Lumberyard Setup Assistant wizard. For more information, see [Running Lumberyard Setup Assistant](lumberyard-launcher-using.md).

1. Configure Asset Processor for iOS.

1. Use your preferred text editor to open the `AssetProcessorPlatformConfig.ini` file. You can find this file in the `lumberyard_version\dev\` directory.

1. Remove the preceding semicolon to uncomment `ios=enabled`.

```
      [Platforms]
      ;pc=enabled
      ;es3=enabled
      ios=enabled
      ;osx_gl=enabled
      ```

1. Save the file.

1. Launch Asset Processor.

1. Navigate to the following directory and double-click `AssetProcessor.exe`:
      + On Windows: `lumberyard_version\dev\Bin64vc141\`
      + On macOS: `lumberyard_version\dev\BinMac64\`

1. In Asset Processor, verify that the **Status** is **Idle**.
![[Idle status in Asset Processor.]]

1. In a command line or Terminal window, do the following:

1. Change directory to the `lumberyard_version\dev\` directory.

1. Type the following:
      + On Windows: `lmbr_waf.bat configure`
      + On macOS: `sh lmbr_waf.sh configure`

1. On your Windows or macOS computer, set the IP address for the remote shader compiler server.

1. Use your preferred text editor to open the `system_ios_ios.cfg` file. You can find this file in the `lumberyard_version\dev\` directory.

1. Set `r_ShaderCompilerServer` to the IP address of your Windows computer that runs the shader compiler.

1. Save the file.

1. Build and deploy the code.

1. Navigate to the `lumberyard_version\dev\Solutions\` directory and open the `LumberyardiOSSDK.xcodeproj` file.

1. Click **Run** to build and deploy the code to your iOS device.

## Using Virtual File System with iOS

### Using Virtual File System with iOS

For assets that change often, set up Asset Processor on your macOS computer to serve them to your iOS app over the virtual file system (VFS). Edit an asset and it reloads on its own, no app restart needed. Loads may run slower this way, since assets come straight from your computer instead of off the mobile device.

### Prerequisites

Before you can use VFS with iOS, [download the usbmuxconnect package] and save it somewhere on your macOS computer.

### Setting up VFS

On your macOS computer, configure VFS so iOS asset processing works.

**To set up VFS on a macOS computer**

1. Do the following to configure Asset Processor for iOS:

1. Navigate to the `lumberyard_version\dev\` directory.

1. Use your preferred text editor to open the `AssetProcessorPlatformConfig.ini` file.

1. Remove the preceding semicolon to uncomment `ios=enabled`.

```
      [Platforms]
      pc=enabled
      ;es3=enabled
      ios=enabled
      ```

1. Save the file.

1. Do the following to update the bootstrap configuration settings:

1. Navigate to the `lumberyard_version\dev\` directory.

1. Use your preferred text editor to open the `bootstrap.cfg` file.

1. Do the following:

1. Set `remote_filesystem` to **1**.

1. Set `ios_connect_to_remote` to **0**.

1. Set `ios_wait_for_connect` to **1**.

1. Set `white_list` to the IP address of your macOS computer.
**Note**
Edit the existing entries rather than adding duplicates of them.

1. Do the following to modify the system configuration file:

1. Navigate to the `lumberyard_version\dev\` directory.

1. Use your preferred text editor to open the `system_ios_ios.cfg` file.

1. Set the `r_AssetProcessorShaderCompiler` console variable to **1**.

1. Save the file.

1. Do the following to connect Asset Processor to the iOS device through the local host:

1. Navigate to the `lumberyard_version\dev\BinMac64` directory and launch Asset Processor.

1. In Asset Processor, on the **Connections** tab, click **Add Connection**.

1. For the new connection, select the **Auto Connect** check box. You can leave the default values for **IP** and **Port**.

1. In a Terminal window, navigate to the location where you saved the usbmuxconnect package.

1. Type the following: `./itnl --iport 22229 --lport 22229`

1. Verify that Asset Processor displays one entry on the **Connections** tab with a status of **Connected**.
**Note**
Should a bind error appear, reboot your macOS computer and try once more.

### Running the VFS Build

Run the VFS build on your macOS computer.

**To run the VFS build**

1. Do the following to update the bootstrap configuration settings:

1. Navigate to the `lumberyard_version\dev\` directory.

1. Use your preferred text editor to open the `bootstrap.cfg` file.

1. Do the following:

1. Set `remote_filesystem` to **1**.

1. Set `ios_connect_to_remote` to **0**.

1. Set `ios_wait_for_connect` to **1**.

1. Build and launch your game for iOS with Xcode. For instructions, see [Creating a Release App](ios-creating-release-app.md).

1. Verify that Asset Processor displays an iOS connection on the **Connections** tab, and that your game runs on the device.
**Note**
When the device can't be reached or no connection shows in Asset Processor, stop the game, unplug and replug the device, and begin again from step 1. An interrupted remote shader compile can leave malformed shaders cached on your Windows computer, and those can break later VFS runs. To clear it up, delete the `lumberyard_version\dev\Cache\game_project_name\ios\user\` directory on your Windows computer. Then restart the shader compiler.

## Legal

### Legal

The Amazon Lumberyard engine, integrated development environment, and related assets and tools are licensed as "Lumberyard Materials" under the terms and conditions of the [AWS Customer Agreement] and the [Lumberyard Service Terms]. Consult those terms and conditions for the specifics.

**Topics**
+ [Lumberyard Redistributables](lumberyard-redistributables.md)
+ [Alternate Web Services](lumberyard-alternate-web-services.md)

## Using Keyboard Shortcuts

### Using Keyboard Shortcuts

Lumberyard supports the following keyboard shortcuts.

**File Menu**

| Keyboard shortcut | Function |
| --- | --- |
| Ctrl+O | Open a level |
| Ctrl+S | Save the level |
| Ctrl+Alt+F | Restore the saved state |
| Ctrl+Alt+H | Save the current state |
| Ctrl+Shift+S | Save the selected object |

**Edit Menu**

| Keyboard shortcut | Function |
| --- | --- |
| G | Toggle snap-to-grid |
| Ctrl+D | Duplicate the selected object |
| Ctrl+Z | Undo the last operation |
| Ctrl+Shift+Z | Redo the last operation |
| Ctrl+Shift+Space | Lock the selection |

**Game Menu**

| Keyboard shortcut | Function |
| --- | --- |
| Ctrl+E | Export the level |
| Ctrl+G | Enter game mode (Esc to exit) |
| Ctrl+P | Enable AI or physics |

**Tools Menu**

| Keyboard shortcut | Function |
| --- | --- |
| M | Open the Material Editor |
| ` | Open the console window |
| [ | Increase the brush radius size |
| ] | Decrease the brush radius size |
| Shift+[ | Decrease the hardness shape of the fall-off curve between the inner and outer radius of the brush |
| Shift+] | Increase the hardness shape of the fall-off curve between the inner and outer radius of the brush |

**Select Toolbar**

| Keyboard shortcut | Function |
| --- | --- |
| 1 | Select the object |
| 2 | Select and move the object |
| 3 | Select and rotate the object |
| 4 | Select and scale the object |
| 5 | Select the terrain area |

**Hide Toolbar**

| Keyboard shortcut | Function |
| --- | --- |
| F | Freeze the selected object |
| H | Hide the selected object |
| Ctrl+F | Unfreeze all objects |
| Ctrl+H | Unhide all hidden objects |

**Constraint Toolbar**

| Keyboard shortcut | Function |
| --- | --- |
| Ctrl+1 | Follow the terrain |
| Ctrl+2 | Lock on the xy-plane |
| Ctrl+3 | Lock on the x-axis |
| Ctrl+4 | Lock on the y-axis |
| Ctrl+5 | Lock on the z-axis |

**Perspective Viewport**

| Keyboard shortcut | Function |
| --- | --- |
| W | Move forward in the viewport |
| A | Move backward in the viewport |
| S | Move left in the viewport |
| D | Move right in the viewport |
| Q | Move up in the viewport |
| E | Move down in the viewport |
| Z | Focus the camera to the selected object in the viewport |
| F3 | Toggle the wireframe view |
| Alt+middle mouse button | Rotate around the selected object |
| Alt+right click | Zoom in and out |
| Ctrl+F1 (or F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F12) | Save the viewport location |
| Shift+F1 (or F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F12) | Move to the saved viewport location |
| Shift+Spacebar | Show or hide helpers |

## Lumberyard Redistributables

### Lumberyard Redistributables

Under the Lumberyard Service Terms, the Lumberyard materials sitting in the directories listed below count as "Lumberyard Redistributables." Where no subdirectories are called out for a directory, every file in that listed directory qualifies as a Lumberyard Redistributable.

**Note**
The Service Terms spell out the limits on using and distributing the Lumberyard materials, source code form included.

**Lumberyard**
+ `\3rdParty\GameLift`
+ `\dev\_WAF_`
+ `\dev\Bin64`
+ `\dev\CloudGemSamples`
+ `\dev\Code\CloudGemSamples`
+ `\dev\Code\CryEngine`
+ `\dev\Code\Framework`
+ `\dev\Code\Launcher`
+ `\dev\Code\MultiplayerProject`
+ `\dev\Code\SamplesProject`
+ `\dev\Code\Sandbox`
+ `\dev\Code\Tools`
+ `\dev\Code\Tools\AssetTagging`
+ `\dev\Code\Tools\ClangReflect`
+ `\dev\Code\Tools\CryCommonTools`
+ `\dev\Code\Tools\CryD3DCompilerStub`
+ `\dev\Code\Tools\CrySCompilerServer`
+ `\dev\Code\Tools\CryXML`
+ `\dev\Code\Tools\DBAPI`
+ `\dev\Code\Tools\GemRegistry`
+ `\dev\Code\Tools\HLSLCrossCompiler`
+ `\dev\Code\Tools\LUARemoteDebugger`
+ `\dev\Code\Tools\PRT`
+ `\dev\Code\Tools\RC`
+ `\dev\Code\Tools\ShaderCacheGen`
+ `\dev\Code\Tools\SphericalHarmonics`
+ `\dev\Code\Tools\AssetProcessor`
+ `\dev\Editor`
+ `\dev\Engine`
+ `\dev\FeatureTests`
+ `\dev\Gems`
+ `\dev\MultiplayerProject`
+ `\dev\ProjectTemplates`
+ `\dev\SamplesProject`
+ `\dev\Tools\Build\waf-1.7.13`
+ `\dev\Tools\lmbr_aws\AWSResourceManager\default-project-content`
+ `\dev\AssetProcessorPlatformConfig.ini`
+ `\dev\bootstrap.cfg`
+ `\dev\editor.cfg`
+ `\dev\engineroot.txt`
+ `\dev\lmbr_aws.cmd`
+ `\dev\lmbr_waf.bat`
+ `\dev\lmbr_waf.exe`
+ `\dev\SetupAssistantConfig.json`
+ `\dev\system_BuildShaderPak_DX11.cfg`
+ `\dev\system_BuildShaderPak_GL4.cfg`
+ `\dev\system_windows_pc.cfg`
+ `\dev\waf_branch_spec.py`
+ `\dev\wscript`

**Asset Collection – Woodland**
+ All directories

**Asset Collection – Beach City**
+ All directories

**Legacy Sample (GameSDK)**
+ All directories

**Starter Game**
+ All directories

## Universal Remote Console

### Universal Remote Console

**Console** commands let you tweak and configure the Lumberyard runtime application. On a PC you can reach the **Console** straight from Lumberyard Editor or from the game, but on mobile platforms you'll need a separate Windows-based program, the Universal Remote Console. It uses the IP address of the machine running the Lumberyard game to reach a remote Lumberyard instance.

The Universal Remote Console runs on a PC and supports both Android and iOS. Put your mobile device and the PC on the same network, and set your firewall to let traffic pass through port 4600.

**To start the Universal Remote Console**

1. Run `lumberyard_version\dev\Tools\RemoteConsole\RemoteConsole.exe`

1. Click the **Full Log** tab to view what the Lumberyard logging system outputs.

**To connect to a Lumberyard game on a mobile device**

1. Within the `system_platform_asset.cfg` file, set the console variable `log_RemoteConsoleAllowedAddresses=[IP address]`, where IP address is the address of the machine on which the remote console runs.

For Android, use the `system_android_es.cfg` file.

For iOS, use the `system_ios_ios.cfg` file.

1. Save the file.

1. With the `.cfg` file updated, deploy the game out to your mobile devices.

For more information, see Deploy with Lumberyard Editor and Creating a Release App.

1. Restart the game if it's already running.

1. Within the Universal Remote Console, click **Targets** on the toolbar.

1. Type the device's IP address under **Custom IP**.

When your network supports assigning a fixed IP address to each device, the `params.xml` file can be edited to register the new target devices, as illustrated below. You'll find this file alongside Universal Remote Console in the same directory, and editing it is fine even while the application runs.

```
<Targets>
<Target name="PC" ip="localhost" port="4600"/>
<Target name="Android" ip="192.168.1.247" port="4600"/>
</Targets>
```

That way you can pick from a device list rather than retyping the IP address every time. After a connection goes through, the status indicator in the lower right corner turns green.

### Issuing Commands

Into the **Type a command** box at the bottom of the window, type a command like those below. The control offers autocomplete and, for some commands (such as `map`), can surface the available options too.

Commands include the following:
+ `cl_DisableHUDText` – Disables HUD text
+ `g_debug_stats` – Enables gameplay events debugging
+ `r_DisplayInfo` – Displays rendering information
+ `r_ProfileShaders` – Displays profiling information for the shaders

## Material ID Mapping in Autodesk 3ds Max

### Material ID Mapping in Autodesk 3ds Max

Distinct materials can be assigned to distinct faces of a mesh (a `.cgf` file). While working inside Autodesk 3ds Max, confirm that your submaterial count is high enough to span every material ID applied to the mesh's faces; if it isn't, those material IDs won't export to Lumberyard properly.

What follows walks through an example built on a multimaterial cube.

**To map multi-material IDs in 3ds Max**

1. Launch 3ds Max, then build and position a cube in the viewport.
![[Image NOT FOUND]]

1. With the cube right-clicked, choose **Convert To**, **Convert to Editable Mesh**. Distinct material IDs can now be applied to its faces.
![[Image NOT FOUND]]

1. Using the 3ds Max top menu, pick **Rendering**, **Material Editor**, **Compact Material Editor**.

1. From that same top menu, select **Rendering**, **Material/Map Browser.**
![[Image NOT FOUND]]

1. Within **Material/Map Browser**, beneath **Materials**, open **Standard**, then double-click **Multi/Sub-Object**. Back in the 3ds Max **Material Editor**, under **Multi/Sub-Object Basic Parameters**, find the material ID list awaiting entries. Click **None** in the **Sub-Material** column to choose the first row, and pick **Standard** from the **Standard** material rollout.
![[Image NOT FOUND]]

1. Within the 3Ds Max **Material Editor**, under **Shader Basic Parameters**, pick **Crytek Shader**.

1. Beneath **Maps**, beside **Diffuse Color**, choose **None**.

1. In **Material/Map Browser**, under **Maps**, double-click **Bitmap**, then double-click to pick the image file you want. The chosen file then shows up in the 3DS Max **Material Editor** against the **Diffuse Color** parameter.
![[Image NOT FOUND]]

1. Still within **Material Editor**, select **Navigation**, **Go to Parent**, repeating it until you are back at the material ID list.

1. Build a second subshader by running steps 5 through 9 again on the list's second row. Choose **Set Number**, then type `2` into the **Number of Materials** pop-up. Only two submaterials now remain in the list.

1. Inside **Material Editor**, under **Name**, type a name.
![[Image NOT FOUND]]

1. With the viewport object selected, go to **Material Editor** and pick **Material**, **Assign to Selection**.

1. Select the hammer icon. Under **Utilities**, pick **Lumberyard Export**, select the object, then choose **Add Selected** so the object lands in the **Geometry Export** list.

1. On the right-side 3ds Max panel, under **Modifier List**, choose **Editable Mesh**, **Polygon**.

1. Pick the top face in the viewport. Then, under **Surface Properties**, choose **Set ID** and enter the value 2. That makes the top face draw from the second material in the finished group.

1. Choose the remaining faces and give their **Set ID** values a value of 1. The resulting face colors should look like the next image.
![[Image NOT FOUND]]

1. Choose **Export Nodes** to produce a `.cgf` file.
![[Image NOT FOUND]]

1. Choose **Create Material** to launch the Lumberyard **Material Editor** along with a file dialog box.

1. Browse to the folder holding your `.cgf` files, then type the same file name you used back in 3ds Max. Doing this lets the `.cgf` file locate its matching `.mtl` file on its own once it loads in the Lumberyard **Material Editor**.
![[Image NOT FOUND]]

1. Within Lumberyard Editor, make a level and open the `.cgf`. Its faces should now carry the correct materials.
