# Creating a Release App: Creating a Release App, Preparing Your Code, Modifying Your Settings, Creating .Pak Files

<a id="source-creating-a-release-app"></a> <a id="source-creating-a-release-app-1"></a> <a id="source-preparing-your-code"></a> <a id="source-modifying-your-settings"></a> <a id="source-creating-pak-files"></a>

With your Lumberyard iOS game complete, you can ready it for the App Store by producing a release app and bundling the assets and shaders into `.pak` files. The steps required are:

1. [Prepare your code](preparing-your-code.md#source-preparing-your-code).

1. [Modify your settings](preparing-your-code.md#source-modifying-your-settings).

1. `[Create `.pak` files](preparing-your-code.md#source-creating-pak-files)`.

1. [Configure the App Store settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-creating-release-app.md#ios-configuring-app-store-settings).

1. [Generate a build](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/ios-creating-release-app.md#ios-generating-app-build).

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
+ [Building Shader .Pak Files](building-shader-pak-files.md)
+ [Deploying Shader .Pak Files](building-shader-pak-files.md)
