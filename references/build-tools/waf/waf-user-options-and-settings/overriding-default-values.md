# Waf User Options and Settings: Overriding Default Values, Overriding user_settings.options Changes, Waf User Settings (user_settings.options)

<a id="source-overriding-default-values"></a> <a id="source-overriding-user_settingsoptions-changes"></a> <a id="source-waf-user-settings-user_settingsoptions"></a>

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

These following sections' tables lay out the options you can override in the `user_settings.options` file. To override any setting, use the **Override Parameter** for the attribute. For more information, see [Overriding user_settings.options Changes](overriding-default-values.md).

**Topics**
+ [default_settings.json Options](default-settings-json-options.md)
+ [Output Folder Options](output-folder-options.md)
+ [Platform-Specific Options](output-folder-options.md)


Prerequisites: [owning Waf User Options and Settings context](default-settings-json.md).
