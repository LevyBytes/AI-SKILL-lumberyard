# Releasing Lumberyard Projects For Android, Lumberyard Android Support

> Lumberyard Materials, Shaders, Decals, and Stencils reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Releasing Lumberyard projects for Android; Lumberyard Android support.

## Releasing Lumberyard projects for Android

### Releasing Lumberyard projects for Android

Gearing up to release on Android can get involved, given the sheer number of steps and the restrictions the Google Play Store demands for publishing. For the full and current list of requirements, see the [Play Store publishing documentation]. This topic walks you through the extra distribution steps, configures things to submit an application over 100Mb to the Google Play Store, and gets your release binaries built.

**Topics**
+ [Configure your signing key](#using-your-signing-key)
+ [Create expansion files (OBBs)](#android-create-expansion)
+ [Release process](#android-release-process)

### Configure your signing key

Submitting to the Google Play Store requires that you sign your application. The [Android signing documentation] covers setting up key signing in depth, along with the steps for uploading your signing key and signed application to Google Play. As it builds your APK, the Lumberyard build system handles the signing for you.

To get key signing set up, you'll first need to [generate an upload key].

1. In a text editor, open the file `lumberyard_install_dir/dev/_WAF_/android/android_settings.json`.

1. Make the following edits.

1. Set the `DISTRO_KEYSTORE_ALIAS` value to your distribution keystore's alias.

1. Set the `DISTRO_KEYSTORE` value to your distribution keystore's path. That path **must** be relative to `lumberyard_install_dir/dev`.

1. Change `BUILD_ENVIRONMENT` to **Distribution**.

```
   {
       "DEV_KEYSTORE_ALIAS" : "development_keystore",
       "DEV_KEYSTORE" : "_WAF_/android/dev.keystore",

"DISTRO_KEYSTORE_ALIAS" : "your-keystore-alias",
       "DISTRO_KEYSTORE" : "your-keystore-path",

"BUILD_TOOLS_VER" : "latest",

"SDK_VERSION" : "android-28",
       "NDK_PLATFORM" : "android-21",

"BUILD_ENVIRONMENT" : "Distribution"
   }
   ```

From here on, building your project requires the `--distro-store-pass` and `--distro-key-pass` arguments — the first is the keystore's own password, the second your Google Play Store upload key's password.

That turns on your ability to produce release builds. To go back to making development builds, set `BUILD_ENVIRONMENT` to **Development** again.

### Create expansion files (OBBs)

**Warning**
 As of Lumberyard version v1.21 and later, the resource compiler job that builds OBB files doesn't ship with the Lumberyard installer. [Download the Android_MakeObb job file] and drop it into the `lumberyard_install_dir/dev/Code/Tools/RC/Config/rc` directory before continuing.
 The `MakeObb` job rides on Lumberyard's older asset management system; the job itself is where you spell out which project-specific resources go into the OBB expansions and which stay out.

The Google Play Store sets limits on how applications may be distributed. An Android application package (APK) tops out at 100MB in size. To ship something larger, lean on either [dynamic content delivery](cloud-canvas-cloud-gem-dc-manager.md) or Android expansion files. The Lumberyard engine already knows how to download, check, and extract expansion files — all you do is create them. Google Play takes two separate OBB files, `main` and `patch`, each capped at 2.0Gb.

How you package your application weighs heavily when releasing to the Google Play Store. Before going on in this section, we recommend reading the [Android Developer documentation for APK expansions].

**Note**
 Keep in mind that these restrictions belong **only** to the Google Play Store. Shipping your application to a different Android storefront or install service means reading that channel's own documentation and grasping what it requires.

If APK expansions are how you've decided to distribute, the steps below set your project up to build OBBs and adjust the engine code so it favors loading loose files pulled from the OBB over hunting for assets within pak files.

1. In Windows Command Prompt or Windows Explorer, navigate to the `lumberyard_install_dir\dev\Code\Tools\RC\Config\rc` folder.

1. Copy the file `RCJob_Generic_Android_MakeObb.xml` to a new file named `RCJob_project-name_Android_MakeObb.xml`.

1. In a text editor, open the file `lumberyard_install_dir\dev\project-name\project.json`.

1. Apply the edits below to the file.

1. If it isn't already, set `app_obfuscator_salt` to a random Base64 string.

1. To enable building main OBB files, set `use_main_obb` to `"true"`.

1. To enable building patch OBB files, set `use_patch_obb` to `"true"`.

1. Set `rc_obb_job` to `RCJob_project-name_Android_MakeObb.xml`.

```
   {
       ...
       "android_settings": {
           "package_name"  : "com.examples.project-name",
           "version_number": 1,
           "version_name"  : "1.0.0",
           "orientation"   : "landscape",
           "app_obfuscator_salt" : "MY_OBFUSCATOR_SALT_BASE_64",
           "use_main_obb" : "(true | false)",
           "use_patch_obb" : "(true | false)",
           "rc_obb_job" : "RCJob_project-name_Android_MakeObb.xml"
       }
   }
   ```

1. Save and close `project.json`.

1. In a text editor, open the file `lumberyard_install_dir\dev\Code\Tools\RC\Config\rc\RCJob_project-name_Android_MakeObb.xml`.

1. Edit the file to create the OBBs you want to build.
   + **If building only a main OBB:** Edit the `<Properties>` values to point at exactly the files you want included in and left out of the main OBB. By default, the whole cache is included while everything the engine needs bundled into the main APK to start up is excluded.
   + **If building only a patch OBB:**

1. Edit the `zip` attribute on the `PakAssets` and `PakUnpackedAssets` jobs so its references go from `${obb_pak}` to `${obb_patch_pak}`.

```
        <PakAssets>
            <Job sourceroot="${src_game}" input="${assets_files}" zip="${obb_patch_pak}" exclude="${assets_files_excludes}" />
        </PakAssets>

<PakUnpackedAssets>
            <Job sourceroot="${tmp_folder}" input="*.*" zip="${obb_patch_pak}" exclude="" />
        </PakUnpackedAssets>
        ```

1. Edit the `<Properties>` values to point at exactly the files you want included in and left out of the patch OBB. By default, the whole cache is included while everything the engine needs bundled into the main APK to start up is excluded.
   + **If building both patch and main OBBs:**

1. Copy the existing `PakAssets` job to a new job, `PakPatchAssets`. Set this new job's attribute values as follows.
        + Change the `input` value to `${patch_files}`.
        + Change the `zip` value to `${obb_patch_pak}`.
        + Change the `exclude` value to `${patch_files_excludes}`.

```
        <PakPatchAssets>
            <Job sourceroot="${src_game}" input="${patch_files}" zip="${obb_patch_pak}" exclude="${patch_files_excludes}" />
        </PakPatchAssets>
        ```

1. Add the following new attributes to `<Properties>`.
        + `patch_files` – The files to fold into the patch OBB. Keep anything from the APK **out** of this, and limit it to the main-OBB files that are actually being patched. When the only files you're patching live in your APK, upload a fresh version to the Google Play Store and have users update the main distributable instead.

Give this value as a semicolon (`;`)-separated list of file paths relative to the asset cache. Globbing is supported.
        + `patch_files_excludes` – Whatever in the cache you'd rather leave out of the patch OBB. Unless you're deliberately pulling assets from the APK or the main OBB into your patch, this value should fold in the string `${assets_files};${assets_files_excludes}`.

Format this value as a semicolon (`;`)-separated list of file paths taken relative to the asset cache. Globbing is supported.
**Tip**
 To hold onto the default `assets_files_excludes` list, we suggest renaming it `engine_files_excludes` and pulling that property into both your `patch_files_excludes` and `assets_files_excludes`.

```
        
        <Properties
            assets_files="main-obb-assets"
            patch_files="patch-obb-assets"

engine_files_excludes="*cmakelists.*;editor\*.*;${levels_pak_excludes};${game_data_pak_excludes};${engine_pak_types};${engine_pak_excludes};${gems_pak_types};${gems_pak_excludes};${pak_files};${pak_files_excludes};${basic_types}"
            assets_files_excludes="assets-not-in-main-obb;${engine_files_excludes}"
            patch_files_excludes="assets-not-in-patch-obb;${engine_files_excludes}"
        />
        ```

The job that creates the APK expansion files only runs during a **release** build. You can always run **debug** or **profile** builds without producing new OBBs.

### Release process

With your signing key set up and either dynamic content delivery configured or your asset-bearing OBBs in place, it's time to build your release!

1. Run `lmbr_waf configure` to regenerate your Android Studio project. This updates your project's Android configuration to flag it as building a release for public deployment to a store. With your project now in Distribution mode, the `--distro-key-pass` and `--distro-store-pass` arguments are required.

```
   lmbr_waf configure --distro-key-pass=key-password --distro-store-pass=store-password
   ```
**Important**
 During Distribution-mode configuration, the warning shown below is harmless to ignore. Your project is still set to use the right keystores and to do what's needed for a Google-Play-Store-ready APK.

```
   [WARN] The Distribution build environment is not currently supported in Android Studio, falling back to the Development build environment.
   ```

Should you have hand-edited your imported Android Studio project, look those edits over to be sure the project regeneration didn't undo anything your release depends on.

1. Switch off any development-time remote connections to the Shader Compiler and Asset Processor.

1. In a text editor, open the file `lumberyard_install_dir\dev\system_android_es3.cfg`.

1. Set `r_AssetProcessorShaderCompiler` to a value of **0**.

```
      r_AssetProcessorShaderCompiler=0
      ```

1. In a text editor, open the file `lumberyard_install_dir\dev\bootstrap.cfg`.

1. Set `remote_filesystem` to a value of **0**.

```
      remote_filesystem=0
      ```

1. Set `connect_to_remote` to a value of **0**.

```
      connect_to_remote=0
      ```

1. Save and close the file.

1. Confirm the Shader Compiler is up, reachable on the very network address and port you built shaders against during development. Unlike development builds, a **release** build relies on the `lumberyard_install_dir/dev/shadercachegen.cfg` configuration file to reach the Shader Compiler.

1. In a text editor, open `lumberyard_install_dir/dev/shadercachegen.cfg`.

1. Set the `r_ShaderCompilerServer` value to the IPv4 address of the shader server you used in development.

1. **When using the shader compiler on localhost (127.0.0.1):** Start the Shader Compiler server on your machine by launching it from `lumberyard_install_dir\dev\Tools\CrySCompileServer\x64\profile\CrySCompileServer.exe`.

1. With everything configured, it's time to build your release. Build with `lmbr_waf` and pass your distribution key information on the command line.

```
   lmbr_waf build_android_armv8_clang_release ^
           --distro-store-pass=distribution-keystore-password ^
           --distro-key-pass=distribution-key-password ^
           -p game_and_engine
   ```

Your APK, together with any OBBs you configured, can now be tested and uploaded to the Google Play Store! Here's where your build products end up.
+ **OBB files:** Located in `lumberyard_install_dir\dev`
+ **APK:** `lumberyard_install_dir\dev\BinAndroidArmv8Clang.Release\project-nameLauncher_w_assets.apk`

Inspect the APK's contents and you'll find the only assets inside are those needed to configure and launch the engine.

## Lumberyard Android support

### Lumberyard Android support

This section introduces the Android system requirements. From there, you'll learn to ready your Amazon Lumberyard installation for Android builds, set your project up for Android support, and build and deploy to devices. And once your development cycle wraps and release time comes, that's covered here too. Throughout, the troubleshooting guide and reference materials are on hand to help clear up whatever snags turn up.

**Topics**
+ [Minimum device requirements](#android-minimum-requirements)
+ [Prerequisites](#android-prerequisites)
+ [Video tutorial](#android-setting-up-environment-video)
+ [Set up your environment to develop for Android with Lumberyard](android-setting-up-environment.md)
+ [Configure Lumberyard projects for Android](android-configure-project.md)
+ [Build and deploy your project for Android](android-build-deploy.md)
+ [Releasing Lumberyard projects for Android](android-deploy-release.md)
+ [Troubleshooting Lumberyard issues on Android](troubleshoot-android.md)
+ [Reference for Android](android-reference.md)

### Minimum device requirements

Lumberyard sets the following floor for deploying to Android. These are bare-minimum device specs only; newer devices run faster and call for fewer optimizations. Most devices that shipped in 2017 or later clear this bar.

****

| --- |--- |
| CPU | ARMv8 quad-core |
| GPU | OpenGL ES 3.0 or 3.1 support |
| OS | Android 5.0 (API level 21) |

Should your Lumberyard project need stiffer minimum specs than these to reach what you'd call acceptable performance, the Google Play Store lets you set your own device and capability requirements. See the [Android documentation] for more information.

### Prerequisites

To get going on your Lumberyard project for Android, you'll need the following software installed alongside Lumberyard. If you have to, [download Lumberyard now](setting-up-downloading-lumberyard.md). You can configure Lumberyard for Android development either at install time or afterward, once your Android tools are set up. See [Set up your environment to develop for Android with Lumberyard](android-setting-up-environment.md) for more information.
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

For instructions on installing the Android SDK and NDK, see the [Android Studio SDK Manager] or [Command-line `sdkmanager`] documentation on the Android developer site. For information on the packages required as part of the Android SDK install, see [Set up your environment to develop for Android with Lumberyard](android-setting-up-environment.md).

### Video tutorial

To get you up and running on Android quickly, a (10:10) video tutorial steps you through installing Android Studio, configuring your Lumberyard project, and getting it running on an Android device.
