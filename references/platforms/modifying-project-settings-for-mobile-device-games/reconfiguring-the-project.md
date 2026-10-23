# Modifying Project Settings for Mobile Device Games: Reconfiguring the Project, Properties, Base Settings, Android Settings, iOS Settings

<a id="source-reconfiguring-the-project"></a> <a id="source-properties"></a> <a id="source-base-settings"></a> <a id="source-android-settings"></a> <a id="source-ios-settings"></a>

Once you've made changes and saved them, the **Project Settings Tool** asks you to reconfigure your project.

Illustration: "For new settings to be applied the project must be reconfigured. Would you like to run configure now?" ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-project-settings-tool.md)).

Choosing to run the `configure` command sends its output to the bottom of the window. After the results read "Reconfiguration Finished," you can turn to the **Deployment Tool** to push the new changes to your device.

**Note**
Choose **Yes** if you want your changes deployed right away. Lumberyard Editor won't run `configure` on its own, nor will it prompt you to do so afterward.

Illustration: The Project Settings Tool displays a successful configure and shows "Reconfiguration Finished." ([source guide](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/mobile-project-settings-tool.md)).

### Properties

The properties below appear in the **Project Settings Tool**.

### Base Settings

The **Base Settings** properties hold for both Android and iOS.

****

| Property | Description |
| --- | --- |
| Project Name | Name that Lumberyard uses to identify the selected project. This value should not be changed. |
| Product Name | Name to be displayed in titles for the executables or apps. |
| Executable Name | File name of the application that runs the project. This value should not be changed. |
| Game Folder | Directory name that stores all of the project's code and resources. This value should not be changed. |
| Game Dll Name | File name of the DLL used to load the game. This value should not be changed. |
| Output Folder | Directory to which the packaged project is exported after being built. |
| Code Folder | A legacy setting that specifies the directory that contains code for the project. |

### Android Settings

The properties below live under **Platforms Settings** on the **Android** tab.

****

| Property | Description |
| --- | --- |
| Package Name | Android application package identifier. Used for generating the project-specific Java activity class and in the `AndroidManifest.xml`.  Must be in dot-separated format. |
| Version Name | Human-readable version number. Used to set the `android: versionName` tag in the `AndroidManifest.xml` and is displayed in [Google Play]. |
| Version Number | Internal application version number. Used to set the `android:versionCode` tag in the `AndroidManifest.xml`.  This value must always be greater than the previously submitted build. Otherwise, submission to Google Play will fail. |
| Orientation | Desired orientation of the Android application. Used to set the `android:screenOrientation` tag in the `AndroidManifest.xml`. |
| Public App Key | Application license key provided by Google Play. Required for using APK expansion files or other Google Play Services. |
| App Obfuscation Salt | Application-specific salt value for (un)obfuscation when using APK expansion files. |
| Rc Job PAK Override | Path to the RC job XML file used to override the normal PAK files generation used in release builds.  Path must be relative to `dev\Bin64\rc`. |
| Rc Job APK Override | Path to the RC job XML file used to override the normal APK Expansion file(s) generation used in release builds.  Path must be relative to `dev\Bin64\rc`. |
| Use Main APK | Specifies whether the Main APK Expansion file should be used. |
| Use Path PAK | Specifies whether the Patch APK Expansion file should be used. |
| Enable Screen Wake Lock | Enables the screen wake lock. If enabled, the device won't go to sleep while the app is running. |
| Disable Immersive Mode | Disables hiding of the top and bottom system bars. |
| Icons | All icon overrides for Android. The **Default** property is used on all overrides that are not explicitly specified. PNG images are required.  Resolutions must be 48px, 72px, 96px, 144px, and 192px. |
| Splashscreens | All splashscreen (the image shown while the app first loads) overrides for Android. The **Default** property is used on all overrides that are not explicitly specified. PNG images are required.  Resolution values are not strictly enforced but the recommended values are 1024 x 640, 1280 x 800, 1920 x 1200, and 2560 x 1600. |

### iOS Settings

The properties below live under **Platforms Settings** on the **iOS** tab.

****

| Property | Description |
| --- | --- |
| Bundle Name | Internal name of the bundle that iOS uses to identify it. This value should not be changed. |
| Display Name | User-visible name of the app that is shown in the app store. |
| Executable Name | Name of the bundle's generated XCode project. This value should not be changed. |
| Bundle Identifier | Uniquely identifies the bundle on iOS. This value should be in reverse-DNS format. |
| Version Name | Release version string for the app that is displayed in the [App Store]. |
| Version Number | Build version number string for the bundle.  This value must be greater than the previous submission to the App Store. |
| Development Region | Default language and region for the app. Defined by the region in which it was developed and the primary language used during development. |
| Requires Fullscreen | Specifies whether the app is required to run in full-screen mode. |
| Hide Status Bar | Specifies whether the status bar is initially hidden when the app launches. |
| Orientations | Select which orientations to enable on the iOS device: **Landscape (right home button)**, **Landscape (left home button)**, **Portrait (bottom home button)** and **Portrait (top home button)**, each turning on that orientation with the home button on the named side of the device. |
| Icons | All icon overrides for iOS. PNG images are required. All resolutions must be exactly as specified. |
| Launchscreens | All launch screen overrides for iOS. PNG images are required. All resolutions must be exactly as specified. |


Prerequisites: [owning command, object or section context](settings-files.md).
