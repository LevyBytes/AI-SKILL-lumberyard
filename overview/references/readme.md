# Readme, Reference For Android, Set Up Your Environment To Develop For Android With Lumberyard, Apply Effect Group At Position

> Lumberyard Overview and Platform reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: README; Reference for Android; Set up your environment to develop for Android with Lumberyard; Apply Effect Group At Position.

## README

### README

**Amazon Lumberyard is no longer offered. We recommend Open 3D Engine, Lumberyard's Apache-licensed successor. O3DE is maintained by the open-source community, including developers from Adobe, AWS, Epic, Microsoft, Intel, Lightspeed Studios, Niantic, and others. Visit O3DE's [website] "website"), [Discord], and [Github].**

### Amazon Lumberyard User Guide

A no-cost, AAA-grade game engine from Amazon, Lumberyard comes wired tightly into both AWS and Twitch.

## Reference for Android

### Reference for Android

This section is a reference for the commands and build settings Lumberyard uses when working with the Android platform. For general information and system-wide build settings or commands, see the following topics.
+ [Waf Commands and Options](waf-commands.md)
+ [Waf Project Settings](waf-project-settings.md)

**Topics**
+ [Build command reference](#android-reference-build)
+ [Waf settings](#android-waf-settings)
+ [Android build configuration file](#android-specific-settings)
+ [Other command-line arguments](#android-command-line-args)
+ [Lumberyard project settings for Android](#android-reference-project-settings)

### Build command reference

This part covers the build variants and commands `lmbr_waf` uses to build and deploy Android projects. The `lmbr_waf` commands take the shape `command_android_armv8_clang_variant`. To deploy a debug build to a device, for example, run the following command:

```
lmbr_waf deploy_android_armv8_clang_debug -p game_and_engine
```

**Tip**
 Because you never have to build the editor or any tools for Android, the `game_and_engine` project spec is always a safe pick for any Android command.

Every legal value for the various pieces of a command is indexed here. You can also list all available Android build commands by running `lmbr_waf --help` from the command line.

### Commands

**build**
Compiles whichever Lumberyard project is currently selected.

**deploy**
Pushes a build to a connected device by hand.

**clean**
Wipes out local build artifacts. This command performs no cleanup on the device.

**package**
Rolls your project's contents into one distributable APK.

### Build variants

**debug**
Switches debugging on. Leaves compile-time optimizations untouched.

**profile**
Switches debugging on. Leaves compile-time optimizations untouched.

**release**
Switches debugging off and strips the debug symbols out of the final build.

### Waf settings

You can drive the Waf build system's settings either by setting an attribute value in `lumberyard_install_dir/dev/_WAF_/user_settings.options`, or by passing an argument on the command line. That configuration file is written in [INI file format]. Each reference table below takes its name from the matching INI section header.

For a full reference of all configurable Waf settings, see [Waf User Options and Settings](waf-user-options-and-settings.md).

**Android Options**

| Attribute (config file) | Parameter (command line) | Description | Default |
| --- | --- | --- | --- |
| android_maven_force_http | --android-maven-force-http-requests | Makes Android Maven library requests fall back to HTTP rather than HTTPS. | False |
| android_asset_mode | --android-asset-mode | Pick one of these asset packaging modes: [[See the AWS documentation website for more details]] For more information on asset modes, see [Handling assets on Android](android-configure-project.md#android-configure-asset-loading). | configuration_default |

**Android Deploy**

| Attribute (config file) | Parameter (command line) | Description | Default |
| --- | --- | --- | --- |
| deploy_android | --deploy-android | Pushes to an Android device once a package command succeeds. | True |
| deploy_android_clean_device | --deploy-android-clean-device | Wipes the app off the target device entirely. | True |
| deploy_android_device_filter | --deploy-android-device-filter | Comma-separated set of Android device IDs to target. Leave it blank to hit every attached device. |  |
| deploy_android_executable | --deploy-android-executable | Places the executable .apk file onto the Android device. | True |
| deploy_android_install_options | --deploy-android-install-options | Hands extra options to the install command. |  |
| deploy_android_replace_apk | --deploy-android-replace-apk | While installing the .apk onto the Android device, applies the -r option to force the package to be replaced. | True |

**Android Project Generator**

| Attribute (config file) | Parameter (command line) | Description | Default |
| --- | --- | --- | --- |
| android_studio_project_folder | --android-studio-project-folder | The folder where the generated Android Studio project gets placed. | Solutions |
| android_studio_project_name | --android-studio-project-name | The name given to the root Android project directory and to the Android Studio project. | LumberyardAndroidSDK |
| generate_android_projects_automatically | --generate-android-projects-automatically | Produces Android Studio projects on its own. | True |

### Android build configuration file

Lumberyard keeps some of its Android-platform settings on their own, in `lumberyard_install_dir\dev\_WAF_\android\android_settings.json`. That file holds a JSON dictionary pairing build-setting names with their values.

**Important**
 After altering any Android settings, run `lmbr_waf configure`. Doing this imports your changes into the generated Android Studio project and its manifest information.

`DEV_KEYSTORE_ALIAS`
 The keystore alias the Android JAR signer uses in the **Development** environment. The build command's environment receives this value as `KEYSTORE_ALIAS`.

`DEV_KEYSTORE`
 Where the keystore for the **Development** environment's Android JAR signer lives. Make this path either absolute or relative to the `lumberyard_install_dir\dev` directory. The build command's environment receives this value as `KEYSTORE`.

`DISTRO_KEYSTORE_ALIAS`
 The keystore alias the Android JAR signer uses in the **Distribution** environment. The build command's environment receives this value as `KEYSTORE_ALIAS`.

`DISTRO_KEYSTORE`
 Where the keystore for the **Distribution** environment's Android JAR signer lives. Make this path either absolute or relative to the `lumberyard_install_dir\dev` directory. The build command's environment receives this value as `KEYSTORE`.

`BUILD_TOOLS_VER`
 Which version of the Android build tools to apply. The value can be **latest** to pull the newest build tools, or a specific version identifier.

`SDK_VERSION`
 Which SDK version to apply. The value must take the form **android-*apilevel***, where *apilevel* is the API level of the SDK.

`NDK_PLATFORM`
 Which NDK version to apply. The value must take the form **android-*version***, where *version* is the major version number of the NDK.

`BUILD_ENVIRONMENT`
Picks which environment you're building for. The only valid values are **Development** and **Distribution** (case-sensitive).
**Development**
The everyday default, used for daily development. Building for Development needs neither a key store nor a signing key.
**Distribution**
 Produces a build bound for the Google Play Store. Here, getting at your signing key and the distribution key store means passing the `--distro-key-pass` and `--distro-store-pass` arguments.

### Other command-line arguments

Some command-line arguments Android builds use stay out of any configuration file, either because they'd hold sensitive data or because they suit one-off use. A few others override settings that change less often.

`--android-sdk-version-override`
Overrides the Android SDK version used in the Java compilation. Takes effect only during configure.

`--android-ndk-platform-override`
Overrides the Android NDK platform version used in the native compilation. Takes effect only during configure.

`--dev-store-pass`
 The development keystore's password. Lumberyard ships a store whose password defaults to `Lumberyard`. The Development environment falls back on that default when this command-line argument is absent.

`--dev-key-pass`
 The development key's password. In its default key store, Lumberyard ships a self-signed key whose password is `Lumberyard`. The Development environment falls back on that default when this command-line argument is absent.

`--distro-store-pass`
The distribution keystore's password. This argument is required whenever you're using the Distribution environment.

`--distro-key-pass`
The distribution key's password. This argument is required whenever you're using the Distribution environment.

`--deploy-android-attempt-libs-only`
 Pushes only the native libraries that changed. When `deploy_android_executable` is on, it wins out if the executable was modified. The option is disregarded when `deploy_android_clean_device` is on. This argument works only when deploying to a rooted device.

### Lumberyard project settings for Android

Each Lumberyard project carries a settings file describing the application and its per-project build settings. You'll find it at `lumberyard_install_dir/dev/project-name/project.json`. Inside that file's JSON dictionary sits the key `android_settings`, whose value is a JSON dictionary holding the settings your project uses when building and deploying for Android.

**`package_name`**
 The Android application's package identifier. It feeds generation of the project-specific Java activity class and forms part of `AndroidManifest.xml`. The identifier must be in reverse domain name format.
For more information, see the [Android Application ID documentation].
Type: String
Default: `"com.lumberyard.sdk"`

**`version_number`**
The application's internal version number. It feeds the `"android:versionCode"` value of `AndroidManifest.xml`.
Type: Integer (32-bit)
Default: `1`

**`version_name`**
A human-readable version number, shown in the Google Play Store. It feeds the `"android: versionName"` value of `AndroidManifest.xml`.
Type: String
Default: `"1.0.0.0"`

**`orientation`**
The Android app's orientation. It feeds the `"android:screenOrientation"` value of `AndroidManifest.xml`.
For valid values, see the [Android Activity documentation].
Type: String
Default: `"landscape"`

**`icons`**
A map of icon override paths keyed by screen DPI. Every entry should be a path relative to `lumberyard_install_dir/Code/project-name/Resources` or an absolute path.
Available options:
+ `default` – Default image used if a specific DPI is not specified
+ `mdpi` – Medium ~160 DPI
+ `hdpi` – High ~240 DPI
+ `xhdp` – Extra high ~320 DPI
+ `xxhdpi` – Extra-extra high ~480 DPI
+ `xxxhdpi` – Extra-extra-extra high ~640 DPI
For more information on Android screen DPI settings, see the [Android screen compatibility documentation].

**Example**

```
"icons" :
{
    "default" : "AndroidLauncher/icon-xhdpi.png",

"mdpi" : "AndroidLauncher/icon-mdpi.png",
    "hdpi" : "AndroidLauncher/icon-hdpi.png",
    "xhdpi" : "AndroidLauncher/icon-xhdpi.png",
    "xxhdpi" : "AndroidLauncher/icon-xxhdpi.png",
    "xxxhdpi" : "AndroidLauncher/icon-xxxhdpi.png"
}
```
Default: `{}`

**`app_public_key`**
The app license key the Google Play store hands you. Required for using APK expansion files or other Google Play Services.
Type: String
Default: `"NoKey"`

**`app_obfuscator_salt`**
The salt used when signing OBB files.
Type: String (Base64)
Default: `""`

**`use_main_obb`**
States whether the "Main" APK Expansion file should be used. This option flips the APK expansion file mode on in release builds.
Type: String (`"true"` | `"false"`)
Default: `"false"`

**`use_patch_obb`**
States whether the "Patch" APK expansion file should be used. This option flips the APK expansion file mode on in release builds.
Type: String (`"true"` | `"false"`)
Default: `"false"`

**`enable_key_screen_on`**
Turns the screen wake lock on or off. Set `true`, the device won't sleep while the activity is active.
Type: String (`"true"` | `"false"`)
Default: `"false"`

**`disable_immersive_mode`**
Stops the top and bottom system bars from being hidden.
Type: String (`"true"` | `"false"`)
Default: `"false"`

**`rc_pak_job`**
Path to the RC job XML file that stands in for the usual APK expansion file generation in release builds.
The path must be relative to `lumberyard_install_dir/dev/Bin64/rc`.
Type: String (Path)
Default: `" RCJob_Generic_Android_MakeObb.xml"`

**`multi_window_options`**
Information for multi-window support when targeting Android N (API 24) or later.
The window-setting keys this dictionary takes are as follows:
**`enabled`**
Turns multi-window support on or off.
Type: Boolean
Default: `false`
**`default_width`**
The density-independent pixel width the application prefers to launch at in multi-window mode. The figure is in dp, always reckoned against a 160dpi screen (1dp = 1 pixel on a 160dpi screen).
Type: Integer
Default: None
**`default_height`**
The density-independent pixel height the application prefers to launch at in multi-window mode. The figure is in dp, always reckoned against a 160dpi screen (1dp = 1 pixel on a 160dpi screen).
Type: Integer
Default: None
**`min_width`**
The smallest density-independent pixel width at which your application can run in multi-window mode. Drop the window below this and your application gets cropped.
The figure is in dp, always reckoned against a 160dpi screen (1dp = 1 pixel on a 160dpi screen).
Type: Integer
Default: None
**`min_height`**
The smallest density-independent pixel height at which your application can run in multi-window mode. Drop the window below this and your application gets cropped.
The figure is in dp, always reckoned against a 160dpi screen (1dp = 1 pixel on a 160dpi screen).
Type: Integer
Default: None
**`gravity`**
Where the window prefers to first appear when launched in multi-window mode.
See the [Android LinearLayout documentation] for valid values.
Type: String
Default: None
Type: Dictionary
Default: Empty

## Set up your environment to develop for Android with Lumberyard

### Set up your environment to develop for Android with Lumberyard

This section takes you through the steps for readying your development environment and Amazon Lumberyard projects to build and deploy to Android. As a start, make sure you've covered the [Prerequisites](android-intro.md#android-prerequisites). To learn the platform-specific steps in configuring and building your project, see [Configure Lumberyard projects for Android](android-configure-project.md) and [Build and deploy your project for Android](android-build-deploy.md).

**Topics**
+ [Lumberyard environment setup](#android-setting-up-environment-steps)
+ [Add Android tools to `PATH`](#android-setting-up-path)
+ [Build system setup](#android-setting-build-system)
+ [Next steps](#android-setting-up-next-steps)

### Lumberyard environment setup

Once you've [installed the prerequisites](android-intro.md#android-prerequisites), set your Lumberyard installation up to permit Android builds.

**To allow Android builds**

1. Start the Lumberyard Setup Assistant. Installing Lumberyard for the first time, Setup Assistant launches on its own. Otherwise, run it from `lumberyard_install_dir\dev\Tools\LmbrSetup\Win\SetupAssistant.exe`.

1.

Using Setup Assistant, select the following capabilities for your Lumberyard configuration:
   + **Run your game project**
   + **Run the Lumberyard Editor and tools**
   + **Compile the game code**
   + **Compile the Lumberyard Editor and tools**
   + **Compile for Android Devices**

With those capabilities selected, choose **Next** to carry on with configuration in the Setup Assistant.

1. Hand over the paths to your Android Studio installation along with the `ndk-build.cmd` and `adb.exe` Android tools commands. From these paths, Lumberyard works out where every Android build tool it relies on sits. If your Android Studio install and its tools went in at the default location, Setup Assistant has likely already detected the paths.

If you installed elsewhere, or Setup Assistant came up empty, supply the paths to the right tools yourself. There's also a **Browse** button you can use to point Windows Explorer at the files you need.

Out of the box, you'll find the tools at these paths.
   + Android Studio installation — `C:\Program Files\Android\Android Studio`
   + `ndk-build.cmd` — `C:\Users\username\AppData\Local\Android\Sdk\ndk\version\ndk-build.cmd`
   + `adb.exe` — `C:\Users\username\AppData\Local\Android\Sdk\platform-tools\adb.exe`
![[The Setup Assistant window displaying the paths for the required Android tools. Each path is surrounded by a colored box and is one of the default paths listed above.]](images/platforms/android/setup-android-dev-2.png)
**Tip**
 If your Android SDK install isn't at `C:\Users\username\AppData\Local\Android\Sdk`, its location may have been changed within Android Studio. To find out where your Android SDKs live, do the following in Android Studio 4.0.x:
 Bring up the **Settings** pane in Android Studio, either via the **File** > **Settings** menu from an open project, or by choosing **Settings** from the startup window.
 In the left navigation pane of the **Settings** window, select **Appearance & Behavior** > **System Settings** > **Android SDK**.
Note the path shown as the **Android SDK Location**. Use that as the base path for locating the Android tools.

![[The Android Studio 4.0.1 "Setup" window. The left navigation has the nodes "Appearance & Behavior", "System Settings", and "Android SDK" expanded. Each is surrounded by a colored box. At the top of the main pane, the text field for "Android SDK Location" is surrounded by a colored box.]](images/platforms/android/android-sdk-location.png)

Once every Android tool carries a green checkmark icon, you're clear to close the Setup Assistant.

1. Check that the API level for the Android SDK you're using is set correctly in the Lumberyard build settings.

1. In a text editor, open the file `lumberyard_install_dir\dev\_WAF_\android\android_settings.json`.

1. Set `SDK_VERSION` to `android-apilevel`, and `NDK_VERSION` to `android-ndk-version`. Plug your development SDK's API level in for *apilevel*, and the NDK's API version in for *ndk-version*.

For example, for Android Q (API level 29) and NDK API version 21, your configuration file will be similar to the following.

```
      {
          "DEV_KEYSTORE_ALIAS" : "development_keystore",
          "DEV_KEYSTORE" : "_WAF_/android/dev.keystore",
          "DISTRO_KEYSTORE_ALIAS" : "distribution_keystore",
          "DISTRO_KEYSTORE" : "_WAF_/android/distro.keystore",
          "BUILD_TOOLS_VER" : "latest",
          "SDK_VERSION" : "android-29",
          "NDK_PLATFORM" : "android-21",
          "BUILD_ENVIRONMENT" : "Development"
      }
      ```

1. Configure the Lumberyard build system.

1. Open a Windows command prompt and navigate to `lumberyard_install_dir\dev`.

1. Run **lmbr_waf configure**.

At this stage, if any required package or tool is missing or Lumberyard wants more configuration, `lmbr_waf configure` reports an error telling you what to install or edit to get your build working. Use either the [Android Studio SDK Manager] or the command-line sdkmanager to install whatever packages or SDKs are absent.

**Important**
 At this point, **don't** rebuild your game or engine. Hold off until after you configure your project for Android, so the Lumberyard tools pick up those changes.

### Add Android tools to `PATH`

When working with Android, having the SDK tools right at the command line pays off. If you're dealing with build infrastructure or working on a development team for your project, we recommend adding the Android build tools to your `PATH` environment variable. To set an environment variable on Windows, follow these steps.

1. Open the Windows **Control Panel** and select **System** > **Advanced system settings**.

1. In the **System Properties** dialog box, select **Environment Variables**.

1. Under **User variables**, edit the **PATH** variable to add the **directories** containing the Android tools. Select the **New** button to add a new value to `PATH`. The values you add are the directories holding the `adb.exe` and `ndk-build.cmd` files.

### Build system setup

With Android support now switched on in Lumberyard, the build system still needs configuring so it picks up your project and turns out Android (`es3`) assets.

1. In a text editor, open the file `lumberyard_install_dir\dev\_WAF_\user_settings.options`.

1. In the configuration file's `[Game Projects]` section, edit `enabled_game_projects` so it includes the project you want to build for Android. This value is a comma-separated list of the projects to generate Android targets for during configuration. Either clear the existing values out, or tack your project's name onto what's there. Say you wanted `SamplesProject`, `MultiplayerSample`, and your own project switched on:

```
   [Game Projects]
   enabled_game_projects = SamplesProject, MultiplayerSample, your-project-name
   ```

1. Save and close the file.

1. In a text editor, open the file `lumberyard_install_dir\dev\AssetProcessorPlatformConfig.ini`.

1. Remove the semicolon to uncomment `es3=enabled`.

```
   [Platforms]
   ;pc=enabled
   es3=enabled
   ;ios=enabled
   ;osx_gl=enabled
   ```

1. Save and close the file.

1. Start the Asset Processor to compile any existing assets for use on Android.

1. See whether the Asset Processor is already up — pop open the Windows system tray and hunt for its icon.
![[The expanded Windows system tray. The icon for the Lumberyard Asset Processor is surrounded by a colored box.]](images/platforms/android/ap-tray-icon.png)

1. If it's running, a double-click on the tray icon brings up the Asset Processor window.

1. If the Asset Processor isn't running, launch it from `lumberyard_install_dir\dev\Bin64vc142\AssetProcessor.exe`.

1. Hold on until the Asset Processor finishes building all your assets for use with Android. When processing wraps up, its status line reads **Idle**.

### Next steps

With your Lumberyard environment now set up for Android, go on to configure, build, and deploy your project onto a device to test.
+ [Configure Lumberyard projects for Android](android-configure-project.md)
+ [Build and deploy your project for Android](android-build-deploy.md)

## Apply Effect Group At Position

### Apply Effect Group At Position

Places an effect group at a chosen point in the world. For effect group `xml` files that carry the **fadeDistance** parameter, this node is the one to use rather than the **[Enable Effect Group](enable-effect-group-node.md)** node.

How strong the effect appears scales with how near the camera sits to the given spot. Calling the node repeatedly lets you stamp the same effect group at several spots. Because the effect strength resets every frame, you have to fire the node on each frame.

See [Setting Effect Strength Based on Camera Distance](effect-groups-strength-camera-distance.md) for more.

**Contents**
+ [Inputs](#apply-effect-group-at-position-node-input)
+ [Outputs](#apply-effect-group-at-position-node-output)

![[applyeffectgroupatposition, applyefffectgroupatpositionnode]]

### Inputs

****

| Pin | Type | Description |
| --- | --- | --- |
| In | Event | Fires the node. |
| Group Name | String | Path, relative, to the effect group xml file. |
| Position | Vector3 | The world spot at which the effect is placed. |

### Outputs

**Outputs**

| Pin | Type | Description |
| --- | --- | --- |
| Out | Event | Fires once the effect begins. |
