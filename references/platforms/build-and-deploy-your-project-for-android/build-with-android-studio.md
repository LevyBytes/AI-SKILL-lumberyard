# Build and deploy your project for Android

<a id="source-build-with-android-studio"></a> <a id="source-deployment-prerequisites"></a> <a id="source-deploy-with-lumberyard-editor"></a> <a id="source-deploy-from-command-line"></a> <a id="source-automatic-deploy-during-build"></a>

You can import the Gradle project `lmbr_waf configure` creates straight into Android Studio, no edits needed. Follow [Android Studio - Import Gradle project] to bring in this project, which sits at `lumberyard_install_dir\dev\Solutions\LumberyardAndroidSDK`. For more, including how to pick targets and set up debugging, read the [Android Studio documentation].

Within Android Studio, targets are known as *Build Variants*, named `project-nameLauncher`. Every build variant turns out the bootstrap executable that loads the named project's assets and code together with the Lumberyard engine.

If the Android build tools at the command line are comfortable territory for you, any Lumberyard target can also be built with those tools or with Gradle. Note that this builds only your executable and leaves the assets unrecompiled.

### Deployment prerequisites

To deploy to an Android device, you'll need the following:
+ An Android device meeting Lumberyard's [minimum requirements](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-intro.md#android-minimum-requirements). Lumberyard projects don't deploy onto an Android emulator.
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

1. Below **Asset Options**, choose your [asset mode](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-configure-project.md#android-configure-asset-loading). Unless the Asset Processor runs remotely, confirm **Asset Processor IP address** is **127.0.0.1 (localhost)**. If the Shader Compiler will be building your shaders, clear the **Use Asset Processor for shaders** checkbox.

1. Click the **Deploy to local device** button.
**Note**
 With your project under source control, a deploy attempt may warn that some files aren't writable. Either check those files out in your source control system, or click **Continue** to overwrite them.

### Deploy from command line

When deployments are rare, or when the Deployment Tool's requirements are beyond reach, deploy-on-build is the fallback. A deployment during build can happen automatically, or you can steer it with a command-line option fed to `lmbr_waf`. If Android Studio is your build environment, you can deploy straight from there too. For more information on using Android Studio for Lumberyard builds, see [Build with Android Studio](build-with-android-studio.md) and the [Android Studio documentation].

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

For a full description of all of the available Android deployment options and their effects, see the [Reference for Android](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-reference.md).


Prerequisites: [owning Build and deploy your project for Android context](connect-to-the-shader-compiler.md).
