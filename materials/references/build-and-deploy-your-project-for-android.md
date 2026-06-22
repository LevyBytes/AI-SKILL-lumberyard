# Build And Deploy Your Project For Android, Configure Lumberyard Projects For Android

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Build and deploy your project for Android; Configure Lumberyard projects for Android.

## Build and deploy your project for Android

### Build and deploy your project for Android

With your [environment set up]() and your [project configured](), the next milestone is compiling your Amazon Lumberyard project for Android and running it on hardware. Across this section you'll wire an attached device up to the [Shader Compiler](), produce a build via `lmbr_waf` or Android Studio, and push it to a device. You'll also pick up how to tell the Lumberyard build system to switch automatic deploy-on-build on or off.

**Topics**
+ [Connect to the Shader Compiler](#running-the-shader-compiler-for-android)
+ [Build your project](#android-build-project)
+ [Deployment prerequisites](#android-deploy-prerequisites)
+ [Deploy with Lumberyard Editor](#run-the-deployment-tool)
+ [Deploy from command line](#deploying-your-app-and-assets)
+ [Next steps](#android-build-next-steps)

### Connect to the Shader Compiler

As you develop, your Lumberyard project reaches out to the Shader Compiler so shaders get generated for your device. It pulls this off by putting a reverse proxy in place between host machine and Android device, which lets it reach the Asset Processor. Bear in mind that a remote Asset Processor, reachable over the VFS, can shoulder shader compilation for you. Walk through [Serving assets over the Virtual File System (VFS)](android-configure-project.md#android-vfs) to configure VFS.

**Important**
 Windows PCs are the only place the Shader Compiler runs. Developing your Android game elsewhere means you'll need access to a server where the Shader Compiler runs and is reachable past a firewall. Running a [Windows GPU-based EC2 instance] is one such option. For more on standing up a dedicated Shader Compiler service, see [Remote Shader Compiler](mat-shaders-custom-dev-remote-compiler.md).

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

1. Point `r_ShaderCompilerPort` at the port the Shader Compiler uses. Out of the box, that port is **61453**. Check the [Remote Shader Compiler Configuration](mat-shaders-custom-dev-remote-compiler.md#mat-shaders-custom-dev-remote-compiler-config) on the Shader Compiler host to find out whether a different port is in play.

```
   r_ShaderCompilerPort=shader-port
   ```

1. Save the file.

1. **If running the Shader Compiler locally:** Open a command prompt and run `adb` to forward traffic from the Shader Compiler port on the device over to the Shader Compiler port on your development machine. The Shader Compiler's default port is **61453**.

```
   adb reverse tcp:shader-port tcp:shader-port
   ```
**Important**
 For this step to work, the `adb` command has to be on the `PATH` environment variable. Walk through [Set up your environment to develop for Android with Lumberyard](android-setting-up-environment.md) to put the Android tools on your `PATH`.

Whether you have to launch the Shader Compiler by hand turns on whether you're using the deployment tool. Lean on the Deployment Tool and the Asset Processor quietly fires up a Shader Compiler in the background for you. Skip it, and starting the Shader Compiler before a deployment is on you. See [Running the Remote Shader Compiler](mat-shaders-custom-dev-remote-compiler.md#mat-shaders-custom-dev-remote-compiler-launch) to learn more.

### Build your project

With asset loading and the shader compiler squared away, you're set to build your Lumberyard project for Android! Build it from the command line, or pull the projects `lmbr_waf configure` produces into Android Studio. This section walks the command-line route, covering the Android targets you can choose and the build-system options reserved for Android use.

**Important**
 If you've [enabled Incredibuild](waf-extensions.md#waf-extensions-incredibuild), switch it off to compile for Android. Lumberyard makes no use of the Incredibuild hooks for Android.

### Build with `lmbr_waf`

With `lmbr_waf`, Android builds run on the `android_armv8_clang` platform. Targeting Android, you keep every usual task, option, build configuration, and spec that `lmbr_waf` offers. To build the game and engine for Android in profiling mode, for example, run `lmbr_waf build_android_armv8_clang_profile -p game_and_engine`.

For more information about the Lumberyard build system, see [Using the Waf Build System](waf-intro.md). For information on the Android-specific build settings and `lmbr_waf` command-line options, see the [Reference for Android](android-reference.md).

### Build with Android Studio

You can import the Gradle project `lmbr_waf configure` creates straight into Android Studio, no edits needed. Follow [Android Studio - Import Gradle project] to bring in this project, which sits at `lumberyard_install_dir\dev\Solutions\LumberyardAndroidSDK`. For more, including how to pick targets and set up debugging, read the [Android Studio documentation].

Within Android Studio, targets are known as *Build Variants*, named `project-nameLauncher`. Every build variant turns out the bootstrap executable that loads the named project's assets and code together with the Lumberyard engine.

If the Android build tools at the command line are comfortable territory for you, any Lumberyard target can also be built with those tools or with Gradle. Note that this builds only your executable and leaves the assets unrecompiled.

### Deployment prerequisites

To deploy to an Android device, you'll need the following:
+ An Android device meeting Lumberyard's [minimum requirements](android-intro.md#android-minimum-requirements). Lumberyard projects don't deploy onto an Android emulator.
+ A device with developer mode and USB debugging turned on. The official [Configure developer options] page in the Android docs explains how to switch these on.
+ A device reachable from an Android debug bridge (*adb*) server on whichever host runs the deployment tools.

### Deploy with Lumberyard Editor

One route the Lumberyard Editor gives you for deploying to a mobile device is the **Lumberyard Deployment Tool**. For a content creator who iterates rapidly, it's an ideal path to on-device testing and validation. Reaching for the Deployment Tool means having the Lumberyard Editor and Asset Processor, plus an Android device hooked to the machine those two run on.

**To use the Deployment Tool**

1. From the Editor main menu, choose **File** > **Project Settings** > **Deploy to device**.

1. Inside the Deployment Tool UI, set the **Target platform** value to **Android ARMv8**.

1. Choose your build configuration, then flip the **Build game** and **Load current level** toggles. Rebuilding the game earns its keep only when you're testing code changes, not mere asset updates.

1. Within the **Deploy** section, open the **Local Device** tab.

1. Beneath **Deployment Settings**, pick your target device. With a single Android device attached, this value needs no change. Check that **Device IP address** reads **127.0.0.1**. On Android, the Deployment Tool sorts out port forwarding and Android-debug-bridge connections by itself.

1. Tick **Clean device** to strip any of your project's files already on the device, installed APKs and all. Reach for this when you're pushing a large asset update.

1. Below **Asset Options**, choose your [asset mode](android-configure-project.md#android-configure-asset-loading). Unless the Asset Processor runs remotely, confirm **Asset Processor IP address** is **127.0.0.1 (localhost)**. If the Shader Compiler will be building your shaders, clear the **Use Asset Processor for shaders** checkbox.

1. Click the **Deploy to local device** button.
**Note**
 With your project under source control, a deploy attempt may warn that some files aren't writable. Either check those files out in your source control system, or click **Continue** to overwrite them.

### Deploy from command line

When deployments are rare, or when the Deployment Tool's requirements are beyond reach, deploy-on-build is the fallback. A deployment during build can happen automatically, or you can steer it with a command-line option fed to `lmbr_waf`. If Android Studio is your build environment, you can deploy straight from there too. For more information on using Android Studio for Lumberyard builds, see [Build with Android Studio](#android-build-project-studio) and the [Android Studio documentation].

**Important**
 Relying on deploy-on-build means making sure your assets are up to date beforehand. That always entails a pass through the Asset Processor and the shader compiler ahead of any build.

### Automatic deploy during build

Early in development, and for anyone touching the Lumberyard engine or code-carrying gems, deploy to a device on every rebuild. It keeps the on-device APK current and ready to test, costing only a little deployment time to the device. As the project swells and assets stack up, you may want this off — copying assets across to the device eats the most time in any deployment.

**To modify the build configuration to automatically deploy**

1. In a text editor, open the `lumberyard_install_dir\dev\_WAF_\user_settings.options` file.

1. Edit the `[Android Deploy]` section of the file to the following:

```
   [Android Deploy]
   deploy_android = True
   deploy_android_clean_device = True
   deploy_android_executable = True
   deploy_android_replace_apk = True
   ```

What you pass on the command line still overrides anything in the configuration file. To compile for Android while *not* deploying, append the arguments shown below so the device keeps its current APK:

```
lmbr_waf build_android_armv8_clang_profile -p all ^
    --deploy-android-executable=False ^
    --deploy-android-clean-device=False ^
    --deploy-android-replace-apk=False
```

Pairing this with the `deploy_android_armv8_clang_profile` build command pays off when the device's executable should stay put but altered assets still need shipping.

For a full description of all of the available Android deployment options and their effects, see the [Reference for Android](android-reference.md).

### Manual deploy during build

Working from the command line with `lmbr_waf`, you govern deployments by tacking on arguments. When you're set to build for deployment, add `--deploy-android-executable=True --deploy-android-clean-device=True --deploy-android-replace-apk=True` to the invocation. Here's the command that deploys during a build:

```
lmbr_waf build_android_armv8_clang_profile -p game_and_engine ^
    --deploy-android-executable=True ^
    --deploy-android-clean-device=True ^
    --deploy-android-replace-apk=True
```

While testing and developing early on, only push to a device once you've verified that your asset settings, the device's network configuration, and the rest of the build configuration suit your project. Fresh APKs need pushing only when you change configurations, edit code, or add gems.

For a full description of all of the available Android deployment options and their effects, see the [Reference for Android](android-reference.md).

### Deploy with `lmbr_waf`

If your game and engine are already built and current, a deployment can run without any build. A deploy-only operation refreshes a device's assets so you can test and preview them, skipping the cost of a full rebuild. You're even free to switch the asset deployment type ahead of a manual deployment.

The `deploy_android_armv8_clang_profile` command carries out deployments. Going this route, be sure to drive the `--deploy-android-*` arguments to spell out exactly what gets cleaned and which assets or binaries land on the device. As a rule, when assets are all you're refreshing, steer clear of cleaning assets off the device and leave the binaries alone. The command below shows an asset-only update:

```
lmbr_waf deploy_android_armv8_clang_profile -p all ^
    --deploy-android-executable=False ^
    --deploy-android-clean-device=False ^
    --deploy-android-replace-apk=False
```

For a full description of all of the available Android deployment options and their effects, see the [Reference for Android](android-reference.md).

### Next steps

Now that your Lumberyard project builds and runs on an Android device, dig into mobile-specific design considerations and what releasing to the Google Play Store involves.
+ [Design Considerations for Creating Mobile Games Using Lumberyard](ios-android-design-considerations.md)
+ [Lumberyard Performance Tuning Guidelines for Mobile Devices](ios-android-performance-guidelines.md)
+ [Updating Graphics Settings for Android and iOS](ios-android-updating-graphics-settings.md)
+ [Releasing Lumberyard projects for Android](android-deploy-release.md)

## Configure Lumberyard projects for Android

### Configure Lumberyard projects for Android

On top of the [system-wide configuration requirements](android-setting-up-environment.md) for building on Android, Amazon Lumberyard also wants a few project-specific settings. Beyond feeding in things like values for the [Android Manifest], these settings govern whether the application can reach the shader compiler, plus the way its assets land on the device. The Asset Processor's Virtual File System (VFS) even lets you reload assets on-device the moment they change.

Covered here are the basics of readying your project to work with Android. For all of the available settings, see [Reference for Android](android-reference.md).

**Important**
 Since project settings affect how your application talks to certain services on the Asset Processor host and alter the Android manifest, changing any of them for your project means a rebuild.

**Topics**
+ [Handling assets on Android](#android-configure-asset-loading)
+ [Serving assets over the Virtual File System (VFS)](#android-vfs)
+ [Custom Android manifests](#custom-manifest-files)

### Handling assets on Android

Working with Android in Lumberyard can get fiddly thanks to the Android platform's restrictions, which shape how Android application packages (APKs) get built and deployed. Because the asset deployment configuration you choose can sway development-time performance a great deal, take care to settle on the one that suits your case. This section breaks down what options exist, when each fits best, and how to set your Lumberyard project up to support each.

Available for deploying assets to devices are these asset modes:
+ `configuration_default` — the build configuration dictates how assets get packed:
  + Under the **debug** and **profile** configurations, `loose_files` mode applies.
  + Under the **release** and **performance** configurations, `project_settings` mode governs how assets, the APK, and any OBB files get built.
+ `loose_files` and `loose_paks` — assets stay *loose*, meaning they're copied onto storage media. For more information about loose files, see [Loose modes](#android-configure-asset-loading-loose).
+ `apk_files` and `apk_paks` — assets are *packed*, meaning they ride inside your APK. For more information about packed files, see [Packed modes](#android-configure-asset-loading-packed).
+ `project_settings` — the configuration drives how assets get packed.

To set which asset mode your deployments use, open `lumberyard_install_dir\dev\_WAF_\user_settings.options` in a text editor and edit the `[Android Options]` section.

```
[Android Options]
android_asset_mode = [ configuration_default | loose_files | loose_paks | apk_files | apk_paks | project_settings ]
```

### Loose modes

Under *loose files* mode (`loose_files` or `loose_paks`), none of your assets get folded into the APK. Assets instead land directly on the Android device's storage media, where the Lumberyard engine reads them at runtime. With `loose_paks`, assets first go into a `.pak` file and are then pushed to the device.

For everyday development — iterating fast on assets and pushing updates to the device — a loose files mode is most likely your fit.

Going loose, we suggest `loose_files` to ease manual inspection of the device's SD card and speed up on-demand asset deployments, trading off a small performance hit on the very first asset load. To point your deployments at loose files mode, open `lumberyard_install_dir\dev\_WAF_\user_settings.options` in a text editor and edit the `[Android Options]` section.

```
[Android Options]
android_asset_mode = loose_files
```

### Packed modes

Whereas plenty of Lumberyard situations equate packed assets with `.pak` files, the *packed assets* (`apk_files` and `apk_paks`) modes tuck your assets into the deployed APK, optionally dropping them into a `.pak` first. The result is sometimes called a *packed APK* — a nod to the assets being packed into the APK rather than shipped separately.

Bundling your assets into an APK lets you deploy a single artifact, which makes these modes great for building APKs to hand out for testing or previews.

Going packed, we suggest `apk_paks`, which brings some performance improvements. To point your deployments at packed assets mode, open `lumberyard_install_dir\dev\_WAF_\user_settings.options` in a text editor and edit the `[Android Options]` section.

```
[Android Options]
android_asset_mode = apk_paks
```

**Tip**
 For large-scale automated testing across many devices, build packed APKs and send them off to [AWS Device Farm].

### Serving assets over the Virtual File System (VFS)

In Lumberyard's early development phase, and for anyone whose asset workflow demands live reloading, the Virtual File System (VFS) streams assets onto a device straight from your dev machine. Acting as a proxy, the Asset Processor is what your Android device dials into for fresh assets. Whenever a product asset gets rebuilt by the Asset Processor, it's pushed to the device and reloaded there. Initial asset deployments aren't the VFS's job — your build configuration's asset mode still governs those — only reloads are.

**To turn on VFS**

1. In a text editor, open the file `lumberyard_install_dir\dev\bootstrap.cfg`.

1. Switch on Asset Processor VFS support by setting `remote_filesystem` to `1`.

```
   remote_filesystem=1
   ```

1. Set the VFS connection information by editing the `remote_ip`, `remote_port`, and `white_list` values. With an Asset Processor running locally, both the remote IP address and allow list should read `127.0.0.1`. The Asset Processor's default port is `45643`.

```
   remote_ip=127.0.0.1
   remote_port=asset_processor_port
   white_list=127.0.0.1
   ```

1. Set up the Lumberyard engine so it connects to the VFS and boots without some assets preloaded.

```
   connect_to_remote=1
   wait_for_connect=0
   ```

1. Set up how the device reaches the shader compiler. Either start the Shader Compiler yourself, or route traffic to it through the Asset Processor.
   + **Connect directly to shader compiler** – See [Connect to the Shader Compiler](android-build-deploy.md#running-the-shader-compiler-for-android) for instructions.
   + **Connect to Asset Processor** – Edit the Android configuration to use the Asset Processor's shader compiler process.

1. In a text editor, open the file `lumberyard_install_dir\dev\system_android_es3.cfg`.

1. Set `r_AssetProcessorShaderCompiler` to a value of `1`.

```
        r_AssetProcessorShaderCompiler=1
        ```

1. Set up port forwarding from the device over to the Asset Processor.

```
   adb reverse tcp:45643 tcp:45643
   ```

1. Rebuild your Lumberyard project for Android and push it to the device.

After this, launching your Lumberyard project has it reach back to the Asset Processor host to do live asset reloads over the VFS.

### Custom Android manifests

For every Android application, Google wants a list of the activities the application will carry out and which device capabilities it requires. Say your project draws on an Android device's live location data — then you have to ensure it holds the right permissions to gather data at the proper intervals and with the proper location precision. Since a Lumberyard project is built from many components, the build tools collect multiple manifests during the build and merge them into one.

Pull in a gem or other component that demands special device access, or that runs its own Android [Activity] or [Intent], and that gem needs an Android manifest file. For the build system to pick it up, the file has to meet this criteria:
+ The file must be named `AndroidManifest.xml` and conform to the [Android manifest format].
+ The gem or module's `wscript` build file must include `android_manifest_path` as a key in the gem definition that's passed to the build system. The value of this key should be the **absolute** path to the directory containing the manifest.

Consider the [microphone gem](gems-system-gem-microphone.md), for example — it leans on an Android manifest to grant your project microphone access. The snippet below, from the microphone gem's `wscript`, defines how the Android manifest file gets located. This excerpt wires the gem to use the manifest at `lumberyard_install_dir\dev\Gems\Microphone\Code\Source\Android\AndroidManifest.xml`.

```
def build(bld):
    manifest_src_root = bld.path.make_node(os.path.join('Source', 'Android'))

kw_dict = dict(
        # ...
        android_manifest_path = [ manifest_src_root.abspath() ],
        # ...
    )

bld.DefineGem(
        **kw_dict
    )
```

For more on the gem building system and working with `wscript` files, see [Gem Structure](gems-system-structure.md) and [Waf Module Files (wscript)](waf-files-module-files-wscript.md). For more background on Android manifests — their purpose and how to lay out their contents — see the [official Android documentation].
