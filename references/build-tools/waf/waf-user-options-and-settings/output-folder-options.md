# Waf User Options and Settings: Output Folder Options, Platform-Specific Options, All Platforms, Android, iOS, macOS

<a id="source-output-folder-options"></a> <a id="source-platform-specific-options"></a> <a id="source-all-platforms"></a> <a id="source-android"></a> <a id="source-ios"></a> <a id="source-macos"></a>

Build output paths, along with folder-name extensions for particular build types and environments, are controlled by the output folder options.

Configuration-based extensions from the Output Folder Name Extensions table can be appended to the output path attributes in the Output Folder table. Waf autogenerates these output path attributes from whichever platforms are enabled. Each target's `lumberyard_version\dev\_WAF_\settings\platforms\platform.target.json\` file supplies the defaults through its `default_folder_name` attribute.

**Output Folder**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| out_folder_android_armv8_clang | --output-folder-android-armv8-clang | The base name of the output folder used by the android_armv8_clang platform. | BinAndroidArmv8Clang |
| out_folder_ios | --output-folder-ios | The iOS target platform's build output path, given as absolute or relative. | BinIos |
| output_folder_darwin_x64 | --output-darwin-x64 | The macOS (Darwin) target platform's build output path, given as absolute or relative. | BinMac64 |
| out_folder_win_x64_vs2017 | --output-folder-win64-vs2017 | The base name of the output folder used by the win_x64_vs2017 platform. | Bin64vc141 |
| out_folder_win_x64_vs2019 | --output-folder-win64-vs2019 | The base name of the output folder used by the win_x64_vs2019 platform. | Bin64vc142 |

Depending on which target platform you build, the name extensions below get tacked onto the output folder. Waf autogenerates these configuration extension options. The defaults come from the `default_output_ext` attribute defined per configuration in the `lumberyard_version\dev\_WAF_\settings\build_configurations.json` file.

**Output Folder Name Extensions**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| output_folder_ext_debug | --output-folder-ext-debug | The name suffix appended to the output folder for debug builds. | Debug |
| output_folder_ext_performance | --output-folder-ext-performance | The name suffix appended to the output folder for performance builds. | Performance |
| output_folder_ext_profile | --output-folder-ext-profile | The name suffix appended to the output folder for profile builds. |  |
| output_folder_ext_release | --output-folder-ext-release | The name suffix appended to the output folder for release builds. | Release |

### Platform-Specific Options

Settings unique to Android, iOS, macOS, and Windows live in files under the `lumberyard_version\dev\_WAF_\settings\platforms\` directory, as called out below.

#### All Platforms

Whether a given platform is built is controlled by the following settings. Each one defaults to the `enabled` key read from that platform's file in the `lumberyard_version\dev\_WAF_\settings\platforms\` directory.

**Enable Platform**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| enable_android_armv8_clang | --enable-android-armv8-clang | Turns on building for the android_armv8_clang platform. | True |
| enable_win_x64_vs2017 | --enable-win64-vs2017 | Turns on building for the win_x64_vs2017 platform. | True |
| enable_win_x64_vs2019 | --enable-win64-vs2019 | Turns on building for the win_x64_vs2019 platform. | True |

#### Android

This material has moved elsewhere in the Lumberyard documentation and now lives in the [Reference for Android](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-reference.md). See [Waf settings](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/android-reference.md#android-waf-settings).

#### iOS

For iOS, the settings below come from the `lumberyard_version\dev\_WAF_\settings\platforms\platform.ios.json` file.

**iOS Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| ios_paks | --ios-paks | Compels .pak files to be produced even in non-release builds. | False |

**iOS Project Generator**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| generate_ios_projects_automatically | --generate-ios-projects-automatically | Produces an Xcode project for iOS on its own. | True |
| ios_project_name | --ios-project-name | What the generated iOS project is named. | LumberyardiOSSDK |
| ios_project_folder | --ios-project-folder | The directory name where generated iOS projects are kept. | Solutions |

#### macOS

For macOS, the settings below come from the `lumberyard_version\dev\_WAF_\settings\platforms\platfrom.darwin_x64.json` file.

**Mac Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| mac_build_monolithic | --mac-build-monolithic | A boolean that picks between a monolithic and a non-monolithic macOS build. | False |
| darwin_paks | --darwin-paks | Compels .pak files to be produced even in non-release builds. | False |

**Mac Project Generator**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| generate_mac_projects_automatically | --generate-mac-projects-automatically | Produces Xcode projects for macOS on its own. | True |
| mac_project_name | --mac-project-name | What the generated project is named. | LumberyardSDK |
| mac_project_folder | --mac-project-folder | The directory name where generated macOS projects are kept. | Solutions |


Prerequisites: [owning Waf User Options and Settings context](default-settings-json.md).
