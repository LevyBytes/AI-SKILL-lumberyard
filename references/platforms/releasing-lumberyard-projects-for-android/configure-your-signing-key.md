# Releasing Lumberyard projects for Android

<a id="source-releasing-lumberyard-projects-for-android-lumberyard-android-support"></a> <a id="source-overview"></a> <a id="source-releasing-lumberyard-projects-for-android"></a> <a id="source-releasing-lumberyard-projects-for-android-1"></a> <a id="source-configure-your-signing-key"></a>

Gearing up to release on Android can get involved, given the sheer number of steps and the restrictions the Google Play Store demands for publishing. For the full and current list of requirements, see the [Play Store publishing documentation]. This topic walks you through the extra distribution steps, configures things to submit an application over 100Mb to the Google Play Store, and gets your release binaries built.

**Topics**
+ [Configure your signing key](configure-your-signing-key.md)
+ [Create expansion files (OBBs)](create-expansion-files-obbs.md)
+ [Release process](release-process.md)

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
