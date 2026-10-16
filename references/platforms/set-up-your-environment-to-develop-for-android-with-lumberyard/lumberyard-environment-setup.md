# Set up your environment to develop for Android with Lumberyard: Lumberyard environment setup, Add Android tools to `PATH`

<a id="source-lumberyard-environment-setup"></a> <a id="source-add-android-tools-to-path"></a>

Once you've [installed the prerequisites](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-intro.md#android-prerequisites), set your Lumberyard installation up to permit Android builds.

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
`Illustration: The Setup Assistant window displaying the paths for the required Android tools. Each path is surrounded by a colored box and is one of the default paths listed above. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-setting-up-environment.md)).(images/platforms/android/setup-android-dev-2.png)`
**Tip**
 If your Android SDK install isn't at `C:\Users\username\AppData\Local\Android\Sdk`, its location may have been changed within Android Studio. To find out where your Android SDKs live, do the following in Android Studio 4.0.x:
 Bring up the **Settings** pane in Android Studio, either via the **File** > **Settings** menu from an open project, or by choosing **Settings** from the startup window.
 In the left navigation pane of the **Settings** window, select **Appearance & Behavior** > **System Settings** > **Android SDK**.
Note the path shown as the **Android SDK Location**. Use that as the base path for locating the Android tools.

`Illustration: The Android Studio 4.0.1 "Setup" window. The left navigation has the nodes "Appearance & Behavior", "System Settings", and "Android SDK" expanded. Each is surrounded by a colored box. At the top of the main pane, the text field for "Android SDK Location" is surrounded by a colored box. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-setting-up-environment.md)).(images/platforms/android/android-sdk-location.png)`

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


Prerequisites: [owning command, object or section context](overview.md).
