# Build and deploy your project for Android

<a id="source-build-and-deploy-your-project-for-android-configure-lumberyard-projects-for-android"></a> <a id="source-overview"></a> <a id="source-build-and-deploy-your-project-for-android"></a> <a id="source-build-and-deploy-your-project-for-android-1"></a> <a id="source-connect-to-the-shader-compiler"></a> <a id="source-build-your-project"></a> <a id="source-build-with-lmbr_waf"></a>

With your `[environment set up]()` and your `[project configured]()`, the next milestone is compiling your Amazon Lumberyard project for Android and running it on hardware. Across this section you'll wire an attached device up to the `[Shader Compiler]()`, produce a build via `lmbr_waf` or Android Studio, and push it to a device. You'll also pick up how to tell the Lumberyard build system to switch automatic deploy-on-build on or off.

**Topics**
+ [Connect to the Shader Compiler](connect-to-the-shader-compiler.md)
+ [Build your project](connect-to-the-shader-compiler.md)
+ [Deployment prerequisites](build-with-android-studio.md)
+ [Deploy with Lumberyard Editor](build-with-android-studio.md)
+ [Deploy from command line](build-with-android-studio.md)
+ [Next steps](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-build-deploy.md#android-build-next-steps)

### Connect to the Shader Compiler

As you develop, your Lumberyard project reaches out to the Shader Compiler so shaders get generated for your device. It pulls this off by putting a reverse proxy in place between host machine and Android device, which lets it reach the Asset Processor. Bear in mind that a remote Asset Processor, reachable over the VFS, can shoulder shader compilation for you. Walk through [Serving assets over the Virtual File System (VFS)](../configure-lumberyard-projects-for-android/serving-assets-over-the-virtual-file-system-vfs.md) to configure VFS.

**Important**
 Windows PCs are the only place the Shader Compiler runs. Developing your Android game elsewhere means you'll need access to a server where the Shader Compiler runs and is reachable past a firewall. Running a [Windows GPU-based EC2 instance] is one such option. For more on standing up a dedicated Shader Compiler service, see [Remote Shader Compiler](../../rendering/shaders/remote-shader-compiler/running-the-remote-shader-compiler.md).

**To connect to the Shader Compiler**

1. In a text editor, open the `lumberyard_install_dir\dev\system_android_es3.cfg` file.

1. Set `r_AssetProcessorShaderCompiler` to a value of **1**.

```
   r_AssetProcessorShaderCompiler=1
```

1. Give `r_ShaderCompilerServer` the IPv4 address of whichever machine the Shader Compiler runs on. If you're not running it in a dedicated environment, go with **127.0.0.1**.

```
   r_ShaderCompilerServer=server-ip
```
**Important**
 Confirm that the **Android device**'s IPv4 address sits in your Shader Compiler's allow list. The device initiates connections to the compiler — they aren't proxied through the host.

1. Point `r_ShaderCompilerPort` at the port the Shader Compiler uses. Out of the box, that port is **61453**. Check the [Remote Shader Compiler Configuration](../../rendering/shaders/remote-shader-compiler/configuration.md) on the Shader Compiler host to find out whether a different port is in play.

```
   r_ShaderCompilerPort=shader-port
```

1. Save the file.

1. **If running the Shader Compiler locally:** Open a command prompt and run `adb` to forward traffic from the Shader Compiler port on the device over to the Shader Compiler port on your development machine. The Shader Compiler's default port is **61453**.

```
   adb reverse tcp:shader-port tcp:shader-port
```
**Important**
 For this step to work, the `adb` command has to be on the `PATH` environment variable. Walk through [Set up your environment to develop for Android with Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-setting-up-environment.md) to put the Android tools on your `PATH`.

Whether you have to launch the Shader Compiler by hand turns on whether you're using the deployment tool. Lean on the Deployment Tool and the Asset Processor quietly fires up a Shader Compiler in the background for you. Skip it, and starting the Shader Compiler before a deployment is on you. See [Running the Remote Shader Compiler](../../rendering/shaders/remote-shader-compiler/running-the-remote-shader-compiler.md) to learn more.

### Build your project

With asset loading and the shader compiler squared away, you're set to build your Lumberyard project for Android! Build it from the command line, or pull the projects `lmbr_waf configure` produces into Android Studio. This section walks the command-line route, covering the Android targets you can choose and the build-system options reserved for Android use.

**Important**
 If you've [enabled Incredibuild](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-extensions.md#waf-extensions-incredibuild), switch it off to compile for Android. Lumberyard makes no use of the Incredibuild hooks for Android.

### Build with `lmbr_waf`

With `lmbr_waf`, Android builds run on the `android_armv8_clang` platform. Targeting Android, you keep every usual task, option, build configuration, and spec that `lmbr_waf` offers. To build the game and engine for Android in profiling mode, for example, run `lmbr_waf build_android_armv8_clang_profile -p game_and_engine`.

For more information about the Lumberyard build system, see [Using the Waf Build System](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-intro.md). For information on the Android-specific build settings and `lmbr_waf` command-line options, see the [Reference for Android](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-reference.md).
