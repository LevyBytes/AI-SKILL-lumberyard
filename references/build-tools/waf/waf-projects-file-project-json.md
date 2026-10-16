# Waf Projects File \(project\.json\): Waf Projects File \(project\.json\), Waf Projects File (project.json)

<a id="source-waf-projects-file-projectjson"></a> <a id="source-waf-projects-file-projectjson-1"></a>

Sitting in each game project directory, the `project.json` file holds data specific to that game project. The names defined here drive both the **enabled_game_projects** setting (`user_settings.options`) and the **--enable-game-projects** build parameter.

The layout of the `project.json` file goes like this:
+ **First level** – Stands for the project, keyed on its name
+ **Second level** – Holds the attributes you can configure per game project

A sample `project.json` file looks like this:

```
    "project_name"      : "SamplesProject",
    "product_name"      : "Samples Project",
    "executable_name"   : "SamplesProjectLauncher",
    "code_folder"       : "Code/SamplesProject",
    "modules"           : ["SamplesProject"],
    "project_id": "{D882E365-54D6-586E-BD78-2650F3057D49}",
```

These are the settings you can configure inside the `project.json` file:

**General settings**

| Value | Description |
| --- | --- |
| executable_name | Name of the built executable file. |
| modules | (List) Base modules for the game |
| product_name | Externally-facing name of the product |

The values below apply only beneath the **android_settings** key:

**Android settings**

| Value | Description |
| --- | --- |
| package_name | The Android application's package identifier. It drives generation of the project-specific Java activity class and feeds into `AndroidManifest.xml`. Has to use dot-separated format. Default: "com.lumberyard.sdk" |
| version_number | The application's internal version number. It populates the `android:versionCode` tag in `AndroidManifest.xml`. Default: 1 |
| version_name | A human-readable version number. It populates the `android: versionName` tag in the `AndroidManifest.xml`. Example: "1.2.3-beta" Default: "1.0.0.0" |
| orientation | The orientation you want for the Android application. It populates the `android:screenOrientation` tag in `AndroidManifest.xml`. Acceptable values are listed here:  Default: "landscape" |
| icons | A map of icon override path(s) for each screen DPI type. All entries require a path that is either relative to &lt;engine&gt;\Code&lt;project&gt;\Resources or an absolute resource path to the PNG image.  Available sub-options. For more information on Android screen DPI settings, consult the official Android documentation page   Example: "icons" :  { "default" : "AndroidLauncher/icon-xhdpi.png", "mdpi" : "AndroidLauncher/icon-mdpi.png", "hdpi" : "AndroidLauncher/icon-hdpi.png", "xhdpi" : "AndroidLauncher/icon-xhdpi.png", "xxhdpi" : "AndroidLauncher/icon-xxhdpi.png", "xxxhdpi" : "AndroidLauncher/icon-xxxhdpi.png" }  Default: Empty |
| splash_screen | A map of splash screen override path(s) for each orientation and screen DPI type. All entries require a path that is either relative to &lt;engine&gt;\Code&lt;project&gt;\Resources or an absolute resource path to the PNG image. Available sub-options (orientation type). Available sub-options for each orientation type. For more information on Android screen DPI settings, consult the official Android documentation page   Example: "splash_screen" :  { "land" : { "default" : "AndroidLauncher/splash-xhdpi.png", "mdpi" : "AndroidLauncher/icon-mdpi.png", "hdpi" : "AndroidLauncher/icon-hdpi.png", "xhdpi" : "AndroidLauncher/icon-xhdpi.png", "xxhdpi" : "AndroidLauncher/icon-xxhdpi.png" }, "port" : { "default" : "AndroidLauncher/icon-xhdpi.png", "mdpi" : "AndroidLauncher/icon-mdpi.png", "hdpi" : "AndroidLauncher/icon-hdpi.png", "xhdpi" : "AndroidLauncher/icon-xhdpi.png", "xxhdpi" : "AndroidLauncher/icon-xxhdpi.png" } } Default: Empty |
| app_public_key | The application license key that Google Play hands out. Needed when you use APK Expansion files or other Google Play Services.  Example:   "MIIBIjANBgkqhkiG9w0BALuMbErYaRdAMIIBCgKCAQEAjvkl+K7rVASNkLExAmPlEoWwsxCX1vx7 uV3IIH5CQIZBRGT8KeYr6ThWlIPhSMKMImj7KxjdYcil8J0rwrVL3cmAYdMM+02ntnBEemGvRVOKx kDaFc5Fw6tJVv3SJ6UyjVtehB7tJupaYdfFe9SVhW0xJZu2YsZLuMbErYaRdrrgXU2Upr547mxuyE HJ7jG7YFVrQgxou1W/71QnExAmPlExi6mlsUJBFN4xADikNWZDlI70iHF6ZYyOspZCbVZ9DScN+D5 oS3KeY/KKd5WOU6BB8NmTY5VZVdUOd4VPRXrYMnRY7FjZJMPujLNvlrAJs5H/G+0wUTR4SI61AiGJ iQIDAQAB" Default: "NoKey" |
| app_obfuscator_salt | An application-specific salt used for (un)obfuscation with APK Expansion files Example: "`8d87473f5b24852836d6512abbd9e9b9869c208`" Default: "" |
| enable_obb_in_dev | Compels APK Expansion file mode on for non-release builds. Its value has to be "true" or "false". Default: "false" |
| use_main_obb | States whether the "Main" APK Expansion file gets used. This switch turns APK Expansion file mode on or off in release builds. Its value has to be "true" or "false". Default: "false" |
| use_patch_obb | States whether the "Patch" APK Expansion file gets used. This switch turns APK Expansion file mode on or off in release builds. Its value has to be "true" or "false". Default: "false" |
| enable_key_screen_on | Turns the screen wake lock on or off (the device stays awake while the application runs). Its value has to be "true" or "false". Default: "false" |
| rc_pak_job | Path to the RC job XML file that overrides the usual PAK-file generation done in release builds. The path has to be relative to *<lumberyard_version>*\Bin64\rc Default: "RcJob_Generic_MakePaks.xml" |
| rc_obb_job | Path to the RC job XML file that overrides the usual APK Expansion file generation done in release builds. The path has to be relative to *<lumberyard_version>*\Bin64\rc Default: " RCJob_Generic_Android_MakeObb.xml" |
