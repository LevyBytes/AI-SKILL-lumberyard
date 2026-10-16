# Reference for Android: Lumberyard project settings for Android

<a id="source-lumberyard-project-settings-for-android"></a>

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


Prerequisites: [owning command, object or section context](build-command-reference.md).
