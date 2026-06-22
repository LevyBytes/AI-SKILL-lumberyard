# Waf User Options And Settings, Placing Distance Clouds, Setting Global Time Of Day Fog

> Lumberyard VFX, Particles, and Rendering reference. Original prose; identifiers preserved verbatim.

## Overview

Covers: Waf User Options and Settings; Placing Distance Clouds; Setting Global \(Time of Day\) Fog.

## Waf User Options and Settings

### Waf User Options and Settings

Within Lumberyard, the Waf options governing configure- and build-time operations come mainly from the following files in the `lumberyard_version\dev\_WAF_` subdirectory:
+ **default_settings.json** – Declares most of the configurable settings that control how Lumberyard and its game projects are built, including the default values.
+ **Platform-specific settings** – Settings and defaults declared in the `settings` sections of `.json` files in the `lumberyard_version\dev\_WAF_\settings\platforms` subdirectory, including the following:
  + `common.android.json` – Options for Android.
  + `platform.darwin_x64.json` – Options for macOS.
  + `platform.ios.json` – Options for iOS.
  + `common.win_msvc.json` – Windows options for Microsoft Visual Studio.
  + `platform.win_x64_vs2017.json` – Windows options for Microsoft Visual Studio 2017.
  + `platform.win_x64_vs2019.json` – Windows options for Microsoft Visual Studio 2019.
+ **user_settings.options** – Use this file to override default values defined in the `default_settings.json` file and platform-specific settings files.

**Topics**
+ [default_settings.json](#waf-user-options-and-settings-default-settings-json-file)
+ [user_settings.options](#waf-user-options-and-settings-user-settings-options-file)
+ [Waf User Settings (user_settings.options)](#waf-files-user-settings)

### default_settings.json

To organize related settings into groups, the `default_settings.json` file and the `settings` sections of platform-specific `.json` files adopt the following format:

```
"Group Name":[
    {
            "long_form": "Command line form",
            "short_form": "Optional short form of the command line option",
            "attribute": "Waf option attribute",
            "default_value": "Default value",
            "description": "Brief description of the setting"
      },...
],
...
```

Each option can carry the following attributes:
+ **long_form** – The long form of the command line argument Waf takes as a command-line override to the setting. It overrides both the default value and any override set in the `user_settings.options` file. The long form is normally written with a leading double hyphen (for example, `--enable-my-option`).
+ **short_form** – (Optional) The command argument override option's short form (`-s`, for example).
+ **attribute** – The attribute name applied during configure and builds. It gets set on the Options WAF module object, and this is the attribute-name form the `user_settings.options` override file uses.
+ **default_value** – The fallback value applied when neither the `user_settings.options` file nor the matching command line argument overrides the setting.
+ **description** – A short note describing the option.

The example below shows the `enabled_game_projects` attribute inside the `Game Projects` section of the `default_settings.json` file.

```
...
"Game Projects": [
        {
            "long_form": "--enabled-game-projects",
            "attribute": "enabled_game_projects",
            "default_value": "StarterGame,CloudGemSamples",
            "description": "Comma-separated list of game projects to enable for compiling"
        }
    ],
...
```

### user_settings.options

Reach for the `user_settings.options` file to override the defaults set in `default_settings.json` and the platform-specific settings `.json` files. This configuration file uses the standard `.cfg` file format (not `.json`), with section names enclosed in brackets, as in the example below:

```
[Game Projects]
;enabled_game_projects = StarterGame,CloudGemSamples
```

The groupings come from the `default_settings.json` file and the platform-specific settings `.json` files. For each setting, the `user_settings.options` file uses the attribute form as it is defined in the matching `.json` file.

### Overriding Default Values

In the `user_settings.options` file, the default values sit commented out, each line beginning with a semicolon ';' comment token. To override one, strip the semicolon off the start of the line and assign the attribute the value you want. The IncrediBuild option, for instance, is off (`False`) by default. To switch it to `True`, edit the matching section of the `user_settings.options` file so it looks like this:

```
[Incredibuild Options]
use_incredibuild = True
;incredibuild_max_cores = 128
;auto_update_incredibuild_settings = False
;incredibuild_profile = Tools/build/waf-1.7.13/profile.xml
```

### Overriding user_settings.options Changes

When you've used the `user_settings.options` file to override a default such as `use_incredibuild`, you can override that change for one run by passing the command line argument defined for the setting, as the example below shows:

```
lmbr_waf build_win_x64_vs2017_profile -p all --use-incredibuild=False
```

**Note**
Overriding a value with the `lmbr_waf` command does not write the new value back into the `user_settings.options` file.

### Waf User Settings (user_settings.options)

Global settings for the Waf build system live in the `user_settings.options` file in the `lumberyard_version\dev\_WAF_` subdirectory. When that `user_settings.options` file is absent, Lumberyard builds a fresh one automatically from the `default_settings.json` and platform-specific `.json` files. Every build consults this file to read the option values that build depends on.

The settings shown can be changed in the file directly or through the **Lumberyard WAF** settings dialog box. Bring up that dialog box by entering the `show_option_dialog` command into Waf like so:

```
lmbr_waf show_option_dialog
```

These following sections' tables lay out the options you can override in the `user_settings.options` file. To override any setting, use the **Override Parameter** for the attribute. For more information, see [Overriding user_settings.options Changes](#waf-user-options-and-settings-user-settings-options-file-overriding).

**Topics**
+ [default_settings.json Options](#waf-files-user-settings-default-settings-json-file-options)
+ [Output Folder Options](#waf-files-user-settings-output-folder-options)
+ [Platform-Specific Options](#waf-files-user-settings-platform-specific-options)

### default_settings.json Options

The tables below lay out the options defined in the `default_settings.json` file.

**Build Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| copy_3rd_party_pdbs | --copy-3rd-party-pdbs | Pulls `.pdb` debugging files over from third-party libraries.  Turning this on raises how much memory your Visual Studio environment consumes. | True |
| crash_handler_token | --crash-handler-token | The token applied when you submit crash reports. |  |
| crash_handler_url | --crash-handler-url | The endpoint to which crash reports are submitted. |  |
| enable_dynamic_file_globbing | --enable-dynamic-file-globbing | Turns on file globbing across every build operation, doing it just once at configure time.  Heavy reliance on file globbing drags down build performance. | False |
| enable_link_time_optimization | --enable-link-time-optimization | When true, turns on link-time optimization and code generation for the performance and release configurations. | False |
| enable_memory_tracking | --enable-memory-tracking | Turns on the `AZCORE_ENABLE_MEMORY_TRACKING` define so the Memory Driller can run and trace every allocation.  Expect a heavy hit to execution times from this. | False |
| enable_msvc_timings | --enable-msvc-timings | Turns on timing output for msvc compile and link steps. | False |
| enable_whole_program_optimization | --enable-whole-program-optimization | When set to True, turns on whole-program optimization for the performance and release builds. | False |
| external_crash_reporting | --external-crash-reporting | Zips and uploads symbols and builds the client with external crash reporting on. Whatever value you set becomes an extra build tag forwarded to the crash reporter system. |  |
| gems_optional | --gems-optional | Lets projects build even without gems.json files. | False |
| generate_debug_info | --generate-debug-info | Produces debug symbols plus .pdb files for the build. | True |
| generate_map_file | --generate-map-file | Produces a map file at link time when the platform allows it. | False |
| generate_sig_debug_output | --sig-delta -s | Emits debug output revealing which signature changes forced a task to rerun. | False |
| layout_binaries_only | --layout-binaries-only | Refreshes only the binaries within an existing layout. Helps programmers iterate quickly. | False |
| layout_hard_linking | --layout-hard-linking | When true, a layout uses hard links instead of full file copies. | True |
| layout_include_pdbs | --layout-include-pdbs | Pulls the .pdb files in when binaries are added to the layout. | False |
| max_parallel_link | --max-parallel-link | Caps how many C++ link operations run at once. | 2 |
| packaged_build_time | --packaged-build-time | A float recording when the build got packaged. |  |
| product_sku | -product-sku | Sets a project-wide define named `PRODUCT_SKU`_value. Where the chosen value lands affects the build and read locations of .pak files and which platform resources from the gem\resources\ directory get used. For a demo build, say, you might set product_sku = demo; once `PRODUCT_SKU`_demo exists, systems can be switched off according to its value. | default |
| symbol_token | --symbol-token | The token applied when uploading symbols. |  |
| uber_file_size | --uber-file-size | The largest content size allowed for auto-generated uber files. | 307200 |
| upload_symbol_list | --upload-symbol-list | The set of symbol patterns to upload for crash reporting. |  |
| use_crcfix | --use-crcfix | Runs the crcfix tool so CRCs in `AZ_CRC` macros are precomputed. | True |
| use_debug_code_generator | --use_debug_code_generator | Picks the code generator in the \Bin64xxxx.Debug directory rather than the one in \Bin64xxxx. | False |
| use_precompiled_header | --use-precompiled-header | Applies a precompiled header during compilation wherever it fits. | True |
| use_uber_files | --use-uber-files | Compiles using uber files. | False |
| version | --force-version | The game project version baked into the game launchers. | 0.0.0.0 |
| win_build_renderer | --win-build-renderer | The renderer type chosen for a monolithic build; either DX11 or DX12. | DX11 |

**Deployment Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| deploy_projects_automatically | --deploy-projects-automatically | Fires the deploy command on its own after every build. | True |

**Game Projects**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| enabled_game_projects | --enabled-game-projects | A comma-separated set of game projects switched on for compiling. The default candidate values are listed in the AWS documentation. | CloudGemSamples, StarterGame |

**IncrediBuild Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| auto_update_incredibuild_settings | --auto-update-incredibuild-settings | Tries on its own to patch the IncrediBuild registry entries when needed. Those registry edits are what let IncrediBuild operate correctly alongside the Waf build system. | False |
| incredibuild_max_cores | --incredibuild-max-cores | Caps how many processes IncrediBuild spawns. | 128 |
| incredibuild_profile | --incredibuild-profile | Which IncrediBuild configuration value gets loaded for IncrediBuild builds. Leave it blank and the value is produced automatically. |  |
| use_incredibuild | -i --use-incredibuild | Relies on IncrediBuild when it's available.  At a minimum, Windows PC builds need the Make and Build tools package, and Android builds also call for the Dev Tools Acceleration package. | False |

**Misc Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| bootstrap_third_party_override | --3rdpartypath | An optional way to hand the \3rdParty directory location to the bootstrap process. |  |
| bootstrap_tool_param | --bootstrap-tool-param | A value the Lumberyard Setup Assistant writes to tell Waf which platforms to turn on.  Setup Assistant configures this for you, so leave it alone rather than editing it by hand. |  |
| has_server_configs | --has-server-configs | An optional toggle that turns on the _dedicated_server configurations. | True |
| has_test_configs | --has-test-configs | An optional toggle that turns on the _test configurations. | True |
| max_cores | --max-cores | How many parallel processes local builds use. Provide a specific value to cap the cores. Setting it at or below 0 lets the build draw on as many cores as the available hardware can supply. | 0 |

**Packaging Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| copy_assets | --always-copy-assets | Applies only to iOS and macOS. As the packaging command runs, every specified asset is copied into the package, debug and profile builds included. | False |
| package_projects_automatically | --package-projects-automatically | Where it's supported, runs the packaging command on its own following each build. Android, iOS, and macOS all support this. | True |
| run_xcode_for_packaging | --runxcode-for-packaging | Applies only to iOS and macOS. While packaging, invokes xcode_* from the command line so the iOS and macOS app bundle resources get generated. | True |

**Visual Studio Project Generator**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| default_project | --visual-studio-solution-default-project | Which Visual Studio project is the default when the solution user options (.suo ) file doesn't set one. | Editor |
| msvs_version | --msvs-version | Which Visual Studio solution version Project Configurator generates for a new project. | 15 |
| specs_to_include_in_project_generation | --specs-to-include-in-project-generation | Which Waf [spec files](waf-files-spec-file.md) are folded into Visual Studio solution generation. | all, game, game_and_engine |
| visual_studio_solution_folder | --visual-studio-solution-folder | The directory name where the generated Visual Studio solution is kept. | Solutions |

### Output Folder Options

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

This material has moved elsewhere in the Lumberyard documentation and now lives in the [Reference for Android](android-reference.md). See [Waf settings](android-reference.md#android-waf-settings).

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

#### Windows

For Visual Studio, the settings below come from the `lumberyard_version\dev\_WAF_\settings\platforms\common.win_msvc.json` file.

**Visual Studio Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| generate_vs_solution_automatically | --generate-vs-solution-automatically | Produces Visual Studio solutions on its own at every configure. | True |

The Visual Studio 2017 settings below are read from the `lumberyard_version\dev\_WAF_\settings\platforms\platform.win_x64_vs2017.json` file.

**Visual Studio 2017 Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| generate_vs2017_projects_automatically | --generate-vs2017-projects-automatically | When the Windows VS2017 platform is on, produces Visual Studio 2017 projects and solutions by itself at every configure. | True |
| vs2017_solution_name | --vs2017-solution-name | What the generated Visual Studio 2017 solution is called. | LumberyardSDK_vs2017 |
| win_vs2017_vcvarsall_args | --win-vs2017-vcvarsall-args | Extra arguments handed to the vcvarsall.bat file. |  |
| win_vs2017_vswhere_args | --win-vs2017-vswhere-args | The arguments handed to vswhere while it finds Visual Studio 2017 executables. By default the ceiling stops just short of Visual Studio's next major release, and the floor is the most recent known ABI break for Lumberyard builds. | -version [15.9.28307.770,16.0) |
| win_vs2017_winkit | --win-vs2017-winkit | Which windows kit Visual Studio 2017 targets when building for Windows. |  |

For Visual Studio 2019, the settings below are read from the `lumberyard_version\dev\_WAF_\settings\platforms\platform.win_x64_vs2019.json` file.

**Visual Studio 2019 Options**

| Attribute | Override Parameter | Description | Default |
| --- | --- | --- | --- |
| generate_vs2019_projects_automatically | --generate-vs2019-projects-automatically | When the Windows VS2019 platform is on, produces Visual Studio 2019 projects and solutions by itself at every configure. | True |
| vs2019_solution_name | --vs2019-solution-name | What the generated Visual Studio 2019 solution is called. | LumberyardSDK_vs2019 |
| win_vs2019_vcvarsall_args | --win-vs2019-vcvarsall-args | Extra arguments handed to the vcvarsall.bat file. |  |
| win_vs2019_vswhere_args | --win-vs2019-vswhere-args | The arguments handed to vswhere while it finds Visual Studio 2019 executables. By default the ceiling stops just short of Visual Studio's next major release, and the floor is the most recent known ABI break for Lumberyard builds. | -version [16.2.29230.47,17.0) |
| win_vs2019_winkit | --win-vs2019-winkit | Which windows kit Visual Studio 2019 targets when building for Windows. |  |

## Placing Distance Clouds

### Placing Distance Clouds

Distance clouds are flat, two-dimensional clouds positioned far away, for example along the horizon or up at high altitudes. They work well for painting a believable far-off sky without hurting rendering performance. They stay put, and you can't fly through them.

**Example Distance Clouds**

**To place distance clouds**

1. [Create an entity.](creating-entity.md)

1. [Add](component-working-adding.md) the [**Mesh**](component-static-mesh.md) component to the entity.

1. Within the **Mesh** component, beside **Mesh asset**, click (**…**).

1. Pick a mesh asset file, then click **OK**.

## Setting Global \(Time of Day\) Fog

### Setting Global (Time of Day) Fog

Global fog lets you model particles spread evenly across the ground that thin out exponentially as height above sea level rises. It faithfully factors in time-of-day lighting and scattered sun rays, so you get a hazy horizon together with sun halos. The same effect can also be used to cast shadows from clouds and objects down through the fog.

**To set global fog parameters**

1. From Lumberyard Editor, open **Tools**, **Other**, **Time Of Day**.

1. In the **Parameters** pane, under **Fog**, set the [Fog Parameters](sky-tod-parameters.md#fog-time-of-day-parameters) however you need.

1. Close the **Time of Day** editor.
