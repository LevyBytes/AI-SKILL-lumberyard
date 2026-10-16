# Waf User Options and Settings

<a id="source-waf-user-options-and-settings-placing-distance-clouds-setting-global-time-of-day-fog"></a> <a id="source-overview"></a> <a id="source-waf-user-options-and-settings"></a> <a id="source-waf-user-options-and-settings-1"></a> <a id="source-default_settingsjson"></a> <a id="source-user_settingsoptions"></a>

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
+ [default_settings.json](default-settings-json.md)
+ [user_settings.options](default-settings-json.md)
+ [Waf User Settings (user_settings.options)](overriding-default-values.md)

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
