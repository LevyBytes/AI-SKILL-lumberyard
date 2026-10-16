# Troubleshooting Lumberyard issues on Android

<a id="source-troubleshooting-lumberyard-issues-on-android"></a> <a id="source-troubleshooting-lumberyard-issues-on-android-1"></a> <a id="source-black-screen-when-launching-on-a-device"></a> <a id="source-maven-repository-warnings"></a>

Development inevitably hits snags, and being aware of the most common problems and their fixes can save you a lot of time. This topic gathers a knowledge base covering many of the difficulties people run into while building an Android project with Amazon Lumberyard. The aim here is to let you pinpoint your problem fast and clear it so you can return to work.

For guidance on authoring assets and tuning renderer settings to boost performance, see [Lumberyard Performance Tuning Guidelines for Mobile Devices](../../platforms/lumberyard-performance-tuning-guidelines-for-mobile-devices/art-guidelines.md).

Everything covered in this section pertains to trouble you hit while building with the Lumberyard tools, or to plain errors thrown by the engine itself when running a project on a device. For broader guidance and steps on debugging your Lumberyard project for Android, consult the [Android Studio Debugger documentation].

When your question goes unanswered here, consider reaching out to the Lumberyard community through one of these channels:
+ [The Lumberyard forums]
+ [The unofficial Lumberyard Discord server]

**Topics**
+ [Black screen when launching on a device](black-screen-when-launching-on-a-device.md)
+ [Maven repository warnings](black-screen-when-launching-on-a-device.md)
+ [Debug release APKs](debug-release-apks.md)

### Black screen when launching on a device

A black screen after launching a build usually points to either a map that failed to load or missing shaders. Work through the following to diagnose and clear it:
+ Examine the logs coming from `adb`. Engine log lines from Lumberyard carry the `LMBR` string, so you can narrow the `adb logcat` output down to just those. The command below, run in a Windows command prompt, pulls the current device logs:

```
  adb logcat -s LMBR
```

For details on `adb logcat` and on improving filtering and which messages show up, see the [official Android logcat command-line tool documentation].
+ Confirm that a map actually loads when the application starts by going through these steps:

1. Open the file `lumberyard_install_dir/dev/project-name/autoexec.cfg` in a text editor.

1. Look in the file for a `map` command. If it is missing or names the wrong map, add the line below or correct the `map` value:

```
     map level-to-load
```

+ Verify that the device is permitted to reach the shader compiler. Run through these steps to confirm your configuration has everything correctly enabled:

1.  When the Shader Compiler sits on a remote host, confirm inbound traffic to the shader compiler's port on that host is permitted. That port defaults to **61453**. For complete details on configuring a connection to a remote shader compiler, see [Remote Shader Compiler](../../rendering/shaders/remote-shader-compiler/running-the-remote-shader-compiler.md).

1.  When the Shader Compiler runs on the same machine that the Android device connects to, confirm port forwarding is configured to route traffic to the host from the device. The Shader Compiler's port defaults to **61453**. Set up device port forwarding by running the command below in a Windows command prompt.

```
     adb reverse tcp:shader-compiler-port tcp:shader-compiler-port
```


1.  Shut down the Shader Compiler, remove any assets it produced, and start it again. On Android, the Shader Compiler places its assets in `lumberyard_install_dir\dev\Cache\project-name\es3\user\cache\shaders`.

1. Remove the application from your device, rebuild, and re-deploy.

For the complete walkthrough of wiring a connection from your device to the Shader Compiler, see [Connect to the Shader Compiler](../../platforms/build-and-deploy-your-project-for-android/connect-to-the-shader-compiler.md) or [Serving assets over the Virtual File System (VFS)](../../platforms/configure-lumberyard-projects-for-android/serving-assets-over-the-virtual-file-system-vfs.md).

### Maven repository warnings

During a Lumberyard build or configure, warnings resembling the following may show up.

```
[WARN] Failed to connect to the Google Maven repository.  Access to Google's main Maven repository may be incomplete.
[WARN] Failed to connect to the Google Maven repository.  Access to Google's main Maven repository may be incomplete.
```

Under the hood, `lmbr_waf` calls the Android build tools, which run on the Gradle build system. Gradle fetches current libraries and performs some version dependency checks by drawing information from Google's Maven repositories. The warnings are not fatal and should not block a build, but updating the Gradle version of the Android Studio project that `lmbr_waf configure` generates will clear them.

**To remove Maven repository errors**

1.  Bring the project at `lumberyard_install_dir/dev/Solutions/LumberyardAndroidSDK` into Android Studio. See [Import a Gradle project to Android Studio].

1.  Let the project finish loading and the first Gradle configure complete.

1.  Somewhere during configuration, Android Studio surfaces a popup notification saying the Gradle plugin is ready to update. Choose **update** in it.
Illustration: A popup notification from Android Studio. The blue text at the far right, "update", is a call to action for the user to select. ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/troubleshoot-android.md)).

1.  A second dialog box then opens, telling you which version it will update to and offering to show release notes. Choose the **Update** button in that dialog to update the Gradle plugin and clear the build warnings.

**Note**
Should you ever regenerate the Android Studio project, you will have to repeat these steps. So long as the project stays intact, running `lmbr_waf configure` is safe and needs no further changes.
