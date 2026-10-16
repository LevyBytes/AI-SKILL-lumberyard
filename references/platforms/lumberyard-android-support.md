# Lumberyard Android support: Lumberyard Android support, Minimum device requirements, Prerequisites, Video tutorial

<a id="source-lumberyard-android-support"></a> <a id="source-lumberyard-android-support-1"></a> <a id="source-minimum-device-requirements"></a> <a id="source-prerequisites"></a> <a id="source-video-tutorial"></a>

This section introduces the Android system requirements. From there, you'll learn to ready your Amazon Lumberyard installation for Android builds, set your project up for Android support, and build and deploy to devices. And once your development cycle wraps and release time comes, that's covered here too. Throughout, the troubleshooting guide and reference materials are on hand to help clear up whatever snags turn up.

**Topics**
+ [Minimum device requirements](lumberyard-android-support.md)
+ [Prerequisites](lumberyard-android-support.md#source-prerequisites)
+ [Video tutorial](lumberyard-android-support.md)
+ [Set up your environment to develop for Android with Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-setting-up-environment.md)
+ [Configure Lumberyard projects for Android](configure-lumberyard-projects-for-android/handling-assets-on-android.md)
+ [Build and deploy your project for Android](build-and-deploy-your-project-for-android/connect-to-the-shader-compiler.md)
+ [Releasing Lumberyard projects for Android](releasing-lumberyard-projects-for-android/configure-your-signing-key.md)
+ [Troubleshooting Lumberyard issues on Android](../debugging/troubleshooting-lumberyard-issues-on-android/black-screen-when-launching-on-a-device.md)
+ [Reference for Android](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-reference.md)

### Minimum device requirements

Lumberyard sets the following floor for deploying to Android. These are bare-minimum device specs only; newer devices run faster and call for fewer optimizations. Most devices that shipped in 2017 or later clear this bar.

****

| --- |--- |
| CPU | ARMv8 quad-core |
| GPU | OpenGL ES 3.0 or 3.1 support |
| OS | Android 5.0 (API level 21) |

Should your Lumberyard project need stiffer minimum specs than these to reach what you'd call acceptable performance, the Google Play Store lets you set your own device and capability requirements. See the [Android documentation] for more information.

### Prerequisites

To get going on your Lumberyard project for Android, you'll need the following software installed alongside Lumberyard. If you have to, [download Lumberyard now](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/setting-up-downloading-lumberyard.md). You can configure Lumberyard for Android development either at install time or afterward, once your Android tools are set up. See [Set up your environment to develop for Android with Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-setting-up-environment.md) for more information.
+ An Android development environment. That's either Android Studio or the standalone command line tools. For developers new to working with Android, we lean toward Android Studio, which bundles the command-line tools. [Download Android developer tools].
+

The required minimum development SDKs:
  + Microsoft Visual Studio 2019 or 2017. [Download Visual Studio from Microsoft].
  + Android NDK r21
  + Android SDK API level 28 (Android 9.0 – Pie). The following libraries and tools are required as part of the SDK installation.
    + Google Play APK Expansion Library
    + Google Play Licensing Library
    + Android SDK Tools
    + Android SDK Platform-Tools
    + Build Tools 26.x.x or later
**Important**
 Google requires that any new app submitted to the Google Play Store be built against an SDK version no more than a year old. To stay within that rule, build against the newest available Android SDK and check for newer versions ahead of each submission to the Google Play Store.

For instructions on installing the Android SDK and NDK, see the [Android Studio SDK Manager] or [Command-line `sdkmanager`] documentation on the Android developer site. For information on the packages required as part of the Android SDK install, see [Set up your environment to develop for Android with Lumberyard](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-setting-up-environment.md).

### Video tutorial

To get you up and running on Android quickly, a (10:10) video tutorial steps you through installing Android Studio, configuring your Lumberyard project, and getting it running on an Android device.
