# Running The Shader Compiler On Amazon Ec2, Creating A Release App, Ios Debugging And Troubleshooting, Building Your Ios App

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Running the Shader Compiler on Amazon EC2; Creating a Release App; iOS Debugging and Troubleshooting; Building Your iOS App.

## Running the Shader Compiler on Amazon EC2

### Running the Shader Compiler on Amazon EC2

Amazon Elastic Compute Cloud (Amazon EC2) offers a [GPU instance] on which you can run the Lumberyard shader compiler for mobile (Android and iOS) and macOS work. As one example, the AWS device farm lets you test a build instead of exposing a PC on a public IP address. Amazon EC2 also has a G2 instance type backing advanced rendering features such as texturing, shadows, and anti-aliasing. For more, see [Amazon EC2 Instances].

Running the Lumberyard shader compiler takes the following:

1. Set up the Amazon EC2 instance.

1. Install virtual network computing (VNC) software.

1. Connect to the shader compiler.

**Topics**
+ [Prerequisites](#ios-android-shader-compiler-amazon-EC2-prerequisites)
+ [Setting Up the Amazon EC2 Instance](#ios-android-set-up-amazon-EC2-instance)
+ [Installing VNC Software](#ios-android-install-VNC-software)
+ [Connecting to the Shader Compiler](#ios-android-connect-shader-compiler)

### Prerequisites

To run the Lumberyard shader compiler on Amazon EC2, you'll need all of the following:
+ AWS account
+ Familiarity with the [AWS Management Console]
+ Understanding of [Amazon EC2 instances], [VNC], security groups, and the Lumberyard tool chain

### Setting Up the Amazon EC2 Instance

Setting up the Amazon EC2 instance first requires requesting a GPU instance through the [Request to Increase Amazon EC2 Instance Limit] link. Once that's granted, work through the steps below. For details on Windows GPU instances, see [Windows Accelerated Computing Instances].

**To set up the Amazon EC2 instance**

1. Open the Amazon EC2 console.

1. From the console dashboard, choose **Launch Instance**.

1. On the **Amazon Machine Image (AMI)** page, enter **GPU**.

1. In the search results, select **Windows Server 2012 R2 with NVIDIA GRID GPU Driver**.

1. On the **Choose an Instance Type** page, select the **g2.2xlarge** type.

1. Choose **Review and Launch** to let the wizard complete the other configuration settings for you.

1. On the **Add Storage** page, add a drive with sufficient space (512 GB minimum).

1. On the **Add Tags** page, add a memorable tag for the computer. For example, **ShaderCompilerMachine**.

1. On the **Review Instance Launch** page, create a new security group or use an existing one.

1. Open port number **61453** for the shader compiler.

1. On the **Review Instance Launch** page, click **Launch**.

1. When prompted for a key pair, select **Choose an existing key pair**, and then select the key pair that you created when getting set up.

1. When you are ready, select the acknowledgement check box, and then click **Launch Instances**.

1. A confirmation page tells you the instance is spinning up. Click **View Instances** to dismiss that page and head back to the console.

### Installing VNC Software

With the Amazon EC2 instance in place, install virtual network computing (VNC) software so you can run the shader compiler on the instance.

**To install VNC software**

1. Using a remote desktop connection, log in to the Amazon EC2 instance.
**Note**
On a Mac, grab Remote Desktop App from the App Store first.

1. Download and install your preferred [VNC software].

1. On your Amazon EC2 instance, run the VNC server.

1. Terminate the remote desktop session.

1. On your local PC, install a VNC client.

1. Using the VNC connection, run the shader compiler on the Amazon EC2 instance.

1. Leave the VNC window open and then follow the steps in [Connecting to the Shader Compiler](#ios-android-connect-shader-compiler).

### Connecting to the Shader Compiler

Use the steps below to reach the shader compiler.

**To connect to the shader compiler**

1. On your computer, open the platform configuration file:
   + For Android, open the `system_android_es3.cfg` file (located in the `lumberyard_version\dev` directory).
   + For iOS, open the `system_ios_ios.cfg` file (located in the `lumberyard_version\dev` directory).

1. Edit the configuration file so `r_ShaderCompilerServer` holds the public IP address of your Amazon EC2 instance. The Amazon EC2 console will give you that IP address.

1. Run your game on your device to connect to the EC2 instance and compile the shaders.

## Creating a Release App

### Creating a Release App

With your Lumberyard iOS game complete, you can ready it for the App Store by producing a release app and bundling the assets and shaders into `.pak` files. The steps required are:

1. [Prepare your code](#ios-preparing-your-code).

1. [Modify your settings](#ios-modifying-your-settings).

1. [Create `.pak` files](#ios-creating-pak-files).

1. [Configure the App Store settings](#ios-configuring-app-store-settings).

1. [Generate a build](#ios-generating-app-build).

### Preparing Your Code

Edit the code in `IConsole.h` so that mobile release builds can be created.

**To modify the IConsole.h file**

1. On your macOS computer, navigate to the `lumberyard_version\dev\Code\CryEngine\CryCommon\` directory.

1. Use your preferred text editor to open the `IConsole.h` file.

1. Modify line 41 as follows:

```
   //Enable modification of CVARS for mobile release builds
   #if defined(AZ_PLATFORM_APPLE_IOS)
   #define ALLOW_CONST_CVAR_MODIFICATIONS 1
   #else
   #define ALLOW_CONST_CVAR_MODIFICATIONS 0
   #endif
   ```

1. Save the file.

### Modifying Your Settings

Edit your system configuration file so the remote shader compiler and the iOS device stop talking to each other. In a release build, rather than compiling shaders on demand, Lumberyard writes them straight onto the iOS device.

**To modify the system configuration file**

1. On your macOS computer, navigate to the `lumberyard_version\dev\` directory.

1. Use your preferred text editor to open the `system_ios_ios.cfg` file.

1. Set the following console variables to **0**.
   + `r_AssetProcessorShaderCompiler`
   + `r_ShadersRemoteCompiler`
   + `r_ShadersAllowCompilation`

1. Save the file.

### Creating .Pak Files

Lumberyard apps pull in their assets and shaders through `.pak` files. Release apps require these `.pak` files, and you have to build them by hand.

**Topics**
+ [Building Shader .Pak Files](#ios-shaders-build-pak-files)
+ [Deploying Shader .Pak Files](#deploying-shader-pak-files-ios)

### Building Shader .Pak Files

The Remote Shader Compiler produces the shaders that get packed into your build. Run your app in profile or debug and look at every surface in your level so each shader permutation is captured. Because Lumberyard handles both GMEM 128 and GMEM 256 and compiles shaders at the highest version a device handles, you have to run your game on two devices — one supporting GMEM 128 and one supporting GMEM 256.

**To generate shaders for your iOS app**

1. Build, deploy, and run your game in profile or debug mode. For information, see [Building Your iOS App](ios-game-building.md).

1. Inside the game, visit every area of every level so that all the shader permutations the game needs get generated. Quit the game once you're done.

**To build a shader .pak file**

1. Run the **Remote Shader Compiler**. For more information, see [Running the Remote Shader Compiler](mat-shaders-custom-dev-remote-compiler.md#mat-shaders-custom-dev-remote-compiler-launch).

1. In a command line window, navigate to the `lumberyard_version\dev\` directory and locate the `lmbr_pak_shaders.sh` file.

1. Invoke `lmbr_pak_shaders.sh` with a command that passes the game project name and the platform.

```
   lmbr_pak_shaders.sh game_project_name METAL ios
   ```
**Example**

For the Samples Project shaders, run this command:

```
   lmbr_pak_shaders.sh SamplesProject METAL ios
   ```

### Deploying Shader .Pak Files

After the batch file finishes building your game project's shader `.pak` file, confirm that these files are present in the `lumberyard_version\dev\Build\ios\game_project_name\` directory:
+ `ShaderCache.pak` – Holds every compiled shader, drawn on only when a shader is absent from the current level's shader cache.
+ `ShaderCacheStartup.pak` – Holds a subset of compiled shaders that speed up the engine's startup.

**To pack assets for your app**

1. Navigate to the `lumberyard_version\dev\` directory.

1. Copy the `Build<game_project_name>_Paks_PC.bat` file and rename it to `Build<game_project_name>_Paks_iOS.bat`.

1. Use your preferred text editor to open the `Build<game_project_name>_Paks_iOS.bat` file.

1. Edit the file as follows:
   + Line 20: `.\%BINFOLDER%\AssetProcessorBatch.exe /gamefolder=game_project_name /platforms=ios`
   + Line 25: `.\%BINFOLDER%\rc\rc.exe /job=%BINFOLDER%\rc\RCJob_Generic_MakePaks.xml /p=ios /game=game_project_name`

1. Save the file.

1. Run the `Build<game_project_name>_Paks_iOS.bat` file and wait for the `.pak` files to finish building.

### Using Shader .Pak Files

Bring the shader .pak files into your Xcode project.

**To use shader .pak files**

1. Navigate to the `lumberyard_version\dev\Cache\game_project_name\ios_paks\` directory. The generated .pak files are saved here.

1. Do one of the following to add the .pak files to your Xcode project:
   + If your `Cache` directory is shared between your Windows and macOS computers, reopen your Xcode project. That adds the files to your `Resources` directory.
   + Copy the `ios_paks` directory into the `lumberyard_version\dev\Cache\game_project_name\` directory on your macOS computer. Then reopen your Xcode project.

### Configuring the App Store Settings

Each Lumberyard project ships with an `Info.plist` file holding default values for these settings:
+ Display name
+ App icon
+ Splash screen
+ Screen orientation
+ Other related settings

The `Info.plist` file lives in the `lumberyard_version\dev\Code\game_project_name\Resources\IOSLauncher\` directory. Default app icons and splash screens sit in the `Images.xcassets` directory. For guidance on using the default app icons and splash screens, see the [Lumberyard Logos and Branding Guidelines].

Make sure the `Info.plist` file is writeable, then edit these settings' values in Xcode. For how to change these settings in Xcode, see [Configuring Your Xcode Project for Distribution].

### Generating a Build

With every required asset and shader `.pak` file generated, Xcode can build, deploy, run, and archive the release version of your iOS app. Use the same workflow you'd use on any Xcode project. For more, see [Prepare for app distribution] in the *XCode Help*.

**To generate a build**

1. On your macOS computer, open Xcode.

1. In Xcode, navigate to your project and then choose **Edit Scheme**.

1. On the project page, for **Build Configuration**, select **release**.

1. Build your project as you would any Xcode project.

1. In the menu, choose **Product**, **Archive**.

1. In the dialog box, on the **Archives** page, click **Export**.

1. Generate your iOS app.

## iOS Debugging and Troubleshooting

### iOS Debugging and Troubleshooting

Because Lumberyard gives you the full source code, you can debug your iOS application in Xcode without any extra Lumberyard-specific steps. For details on debugging and profiling an iOS application, see [Debugging] in the official Apple developer documentation.

**Unable to see activity in the shader compiler window**
Compiling the subset of shaders your game needs, on demand, requires connecting to the shader compiler on your PC. Check the shader compiler window's output to confirm your app connected properly and pulled down all its shaders. If the window still shows nothing, verify your setup by following the instructions on the [Run the Remote Shader Compiler](ios-game-building.md#ios-run-the-remote-shader-compiler) page.

**Assets appear out of date on iOS devices**
Any changes you make and save to your project in Lumberyard Editor show up on your iOS device automatically the next time you deploy. Confirm your `cache` folder is shared between your PC and Mac. Should Xcode throw errors during deployment to your iOS devices, or your assets look stale on them, try cleaning the product from Xcode (click **Product**, **Clean**), which wipes the `.app` package built into `BinIos` or `BinIos.Debug` (debug builds) in the directory where Lumberyard was installed.

Cleaning the project does not create a full rebuild of the iOS application

Lumberyard runs a custom build step to produce the final executable and the temporary C++ object files, which land in the `\BinTemp\ios_debug` or `\BinTemp\ios_profile` directory under your Lumberyard install. Unlike an ordinary Xcode project, forcing a full rebuild of the iOS application means manually emptying the output folder or running one of these Waf commands from a Terminal window:
+ To build debug, run the following command: `lmbr_waf.sh clean_ios_debug`
+ To build profile, run the following command: `lmbr_waf.sh clean_ios_profile`
+ To build release, run the following command: `lmbr_waf.sh clean_ios_release`

**Observed frame rate varies greatly**
As your iOS application runs, the frame rate you see can shift depending on which build (debug or profile) you're running, whether the Xcode debugger is attached, and whether Metal API validation is on. To show the frame rate in the screen's upper right corner, set the `r_DisplayInfo` configuration variable to **1** or higher. A freshly generated Xcode project has its default build scheme set up for debugging. To test or profile how fast your application runs, we suggest you [edit your active scheme] to use a profile build. Clear **Debug executable** and switch off **Metal API Validation**. On top of that, set the target resolution with the `r_WidthAndHeightAsFractionOfScreenSize` console variable or with the `r_width` and `r_height` console variables in the `system_ios_ios.cfg` file. It defaults to 1, but dropping the target render resolution can help performance. When the target render resolution falls below the default (the device's native resolution), Lumberyard applies an anti-aliasing algorithm to keep visual quality close to native.

## Building Your iOS App

### Building Your iOS App

Get your build environment ready and produce an app that will run on an iOS device.

The steps required are:

1. [Configure a game project](#ios-configure-your-game-project).

1. [Prepare your assets](#ios-prepare-your-assets).

1. [Configure the build system](#ios-configure-the-build-system).

1. [Modify your user settings](#ios-modify-your-user-settings).

1. [Run the Remote Shader Compiler](#ios-run-the-remote-shader-compiler).

1. [Build code from the command line](#ios-build-code-from-command-line).

### Step 1: Configure a Game Project

There are two ways to configure a game project:
+ Start from the [Samples Project](sample-projects-levels-intro.md) in the `lumberyard_version\dev\` directory as the basis for your own game project.
+ Make a brand-new game project. For more information, see [Creating and Switching Game Projects](configurator-projects.md).

**To configure a game project**

1. On your Windows computer, navigate to the `lumberyard_version\dev\Tools\LmbrSetup\Mac\` directory and open the Project Configurator.

1. In the Project Configurator, do one of the following:
   + Select **SamplesProject** and then click **Set as default**. Follow the instructions for [switching game projects](configurator-projects.md#project-configurator-different-project).
   + Click **Create new**. Follow the instructions for [creating a game project](configurator-projects.md).

1. If you created a new game project, do the following:

1. In the Project Configurator, select your game project name and then click **Set as default**.

1. In Lumberyard Editor, open your level and then press **Ctrl+E**. Doing so exports the levels you've built.

1. (Optional) Set system components and memory options for your game project. For more information, see [Configuring Advanced Settings](configurator-advanced.md).

### Step 2: Prepare Your Assets

Your app's data can be generated on either a Windows or a macOS computer. Going the Windows route means putting your Windows computer and iOS device on the same network. For more information, see the [Run the Remote Shader Compiler](#ios-run-the-remote-shader-compiler) page.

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

### Step 3: Configure the Build System

Building the engine and tools code for macOS or Windows both sets up the build system and produces the Xcode project files.

**To configure the build system**

1. In a command line window, type `sh lmbr_waf.sh configure`

1. Verify that you see the following in the comments from the build system:

```
   mac config
   [WAF] 'xcode_ios' finished successfully (3.610s)
   [WAF] 'xcode_mac' finished successfully (3.507s)
   ```

### Step 4: Modify Your User Settings

Edit your configuration file to speed up compilation and deployment as you build your game project.

**To modify your user settings**

1. Use your preferred text editor to open the `user_settings.options` file. You can find this file in the `lumberyard_version\dev\_WAF_\` directory.

1. Under `[Build Options]`, set `use_uber_files` to **True**.

1. Save the file.

### Step 5: Run the Remote Shader Compiler

For high-quality, realistic graphics, Lumberyard leans on a flexible shader system. While developing, running a game on an iOS device requires a connection to your Windows or macOS computer's remote shader compiler. That compiles, on demand, the subset of shaders your game needs.

Each time a new shader comes up, the game pauses while the remote shader compiler builds that binary shader permutation and returns it to your device. From then on, the shader stays cached on your device until the app is deleted. When release time comes, you have to gather and bundle every cached binary shader.

**Note**
The remote shader compiler can also run on an Amazon EC2 instance. For information, see [Running the Shader Compiler on Amazon EC2](ios-android-running-shader-compiler-amazon-EC2.md).

### Prerequisites

Using the remote shader compiler requires the following:
+ (First time only) Create a `config.ini` file telling the remote shader compiler which addresses to accept connections from. The procedure below has the instructions.
+ Put the remote shader compiler host computer and the iOS device on the same network, and set any firewalls to let traffic through port 61453.
+ Set up the system configuration file (`system_ios_ios.cfg`) so the mobile device connects to the remote shader compiler on your computer.

An allow list lets you name which IP addresses may connect to your remote shader compiler. For information, see [Creating an allow list for the Remote Shader Compiler](mat-shaders-custom-dev-remote-compiler.md#mat-shaders-custom-dev-remote-compiler-allow).

### Enabling a Connection Between the iOS App and the Remote Shader Compiler

For your iOS app to reach the shader compiler, certain configuration files have to be modified.

**To allow your iOS app to connect to the shader compiler**

1. Do the following on your macOS computer:

1. Use your preferred text editor to open the `system_ios_ios.cfg` file. You can find this file in the `lumberyard_version/dev/` directory.

1. Set the `r_ShaderCompilerServer` console variable to the IP address of the host computer on which you are running the shader compiler.

1. Save the file.

1. Do the following on your computer that runs the shader compiler:

1. If one doesn't yet exist, create a `config.ini` file in one of the following directories:
      + On Windows: `lumberyard_version\dev\Tools\CrySCompileServer\x64\profile\`
      + On macOS: `lumberyard_version/dev/Tools/CrySCompileServer/osx/profile/`

1. Use your preferred text editor to open the `config.ini` file.

1. For `whitelist=<device ip address>`, replace `<device ip address>` with the IP address, in CIDR format, of your iOS device.

1. Save the file.

1. On your shader compiler host computer, launch `CrySCompileServer` from one of the following directories:
   + On Windows: `lumberyard_version\dev\Tools\CrySCompileServer\x64\profile\`
   + On macOS: `lumberyard_version/dev/Tools/CrySCompileServer/osx/profile/`

### Step 6: Build Code from a Command Line

Set up and build the various targets of your app according to how you're developing. A debug, profile, or release build is available.
+ Debug – Lets you watch your code execute under a debugger. This build is the slowest to run.
+ Profile – Lets you debug your code, though some of it may be optimized and harder to trace. This build runs faster on your iOS device.
+ Release – Bundles in every required asset and shader `.pak` file for a release version of your iOS game. This build runs the fastest, but generating it takes special steps. For more information, see [Creating a Release App](ios-creating-release-app.md).

Building code from a command line adds one more step before your app will run on an iOS device. In Xcode, open the `LumberyardiOSSDK.xcodeproj` project generated in the `lumberyard_version/dev/Solutions/` directory. From there, choose your device, then follow the usual flow to build and run on it, set breakpoints, and inspect variables.

**To build code from a command line**

1. On your macOS computer, in a Terminal window, navigate to the `lumberyard_version/dev/` directory.

1. Build various targets of your game:
   + To build debug, type: `sh lmbr_waf.sh build_ios_debug -p all`
   + To build profile, type: `sh lmbr_waf.sh build_ios_profile -p all`
   + To build release, type: `sh lmbr_waf.sh build_ios_release -p all`
