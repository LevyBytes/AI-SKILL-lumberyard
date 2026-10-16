# Building Your iOS App

<a id="source-step-3-configure-the-build-system"></a> <a id="source-step-4-modify-your-user-settings"></a> <a id="source-step-5-run-the-remote-shader-compiler"></a> <a id="source-prerequisites-1"></a> <a id="source-enabling-a-connection-between-the-ios-app-and-the-remote-shader-compiler"></a>

Building the engine and tools code for macOS or Windows both sets up the build system and produces the Xcode project files.

**To configure the build system**

1. In a command line window, type `sh lmbr_waf.sh configure`

1. Verify that you see the following in the comments from the build system:

   mac config
   [WAF] 'xcode_ios' finished successfully (3.610s)
   [WAF] 'xcode_mac' finished successfully (3.507s)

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
The remote shader compiler can also run on an Amazon EC2 instance. For information, see [Running the Shader Compiler on Amazon EC2](../running-the-shader-compiler-on-amazon-ec2/prerequisites.md).

### Prerequisites

Using the remote shader compiler requires the following:
+ (First time only) Create a `config.ini` file telling the remote shader compiler which addresses to accept connections from. The procedure below has the instructions.
+ Put the remote shader compiler host computer and the iOS device on the same network, and set any firewalls to let traffic through port 61453.
+ Set up the system configuration file (`system_ios_ios.cfg`) so the mobile device connects to the remote shader compiler on your computer.

An allow list lets you name which IP addresses may connect to your remote shader compiler. For information, see [Creating an allow list for the Remote Shader Compiler](../../rendering/shaders/remote-shader-compiler/configuration.md).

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



Prerequisites: [owning Building Your iOS App context](configure-a-game-project.md).
