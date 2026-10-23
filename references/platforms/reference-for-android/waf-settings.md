# Reference for Android: Waf settings, Android build configuration file

<a id="source-waf-settings"></a> <a id="source-android-build-configuration-file"></a>

You can drive the Waf build system's settings either by setting an attribute value in `lumberyard_install_dir/dev/_WAF_/user_settings.options`, or by passing an argument on the command line. That configuration file is written in [INI file format]. Each reference table below takes its name from the matching INI section header.

For a full reference of all configurable Waf settings, see [Waf User Options and Settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/waf-user-options-and-settings.md).

**Android Options**

| Attribute (config file) | Parameter (command line) | Description | Default |
| --- | --- | --- | --- |
| android_maven_force_http | --android-maven-force-http-requests | Makes Android Maven library requests fall back to HTTP rather than HTTPS. | False |
| android_asset_mode | --android-asset-mode | Pick one of these asset packaging modes: **configuration_default** chooses packaging from the current build configuration (for example, `loose_files` for debug or profile and `project_settings` for release or performance); **loose_files** leaves the compiled assets unprocessed; **apk_files** packs the compiled assets inside the APK; **project_settings** takes the mode from the `project.json` settings. For more information on asset modes, see [Handling assets on Android](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-configure-project.md#android-configure-asset-loading). | configuration_default |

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


Prerequisites: [owning command, object or section context](build-command-reference.md).
