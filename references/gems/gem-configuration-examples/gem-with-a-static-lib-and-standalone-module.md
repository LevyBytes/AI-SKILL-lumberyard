# Gem Configuration Examples: Gem with a StaticLib and Standalone Module

<a id="source-gem-with-a-staticlib-and-standalone-module"></a>

In this sample, the gem carries a `StaticLib` module and a `Standalone` module, each given a name.

```
{
    "GemFormatVersion": 4,
    "Uuid": "089562a2cbbd41749b359f85fa04f1c9",
    "Name": "CrashReporting",
    "DisplayName": "CrashReporting",
    "Version": "0.1.0",
    "Summary": "Enable external crash reporting for a game project",
    "Tags": ["Untagged"],
    "IconPath": "preview.png",
    "Modules": [
        {
            "Type": "StaticLib",
            "Name": "StaticLibrary"
        },
        {
            "Type": "Standalone",
            "Name": "Uploader"
        }
    ]
}
```

The gem's `wscript` file follows.

```
def build(bld):
 
    bld.DefineGem(
        StaticLibrary = dict(
            platforms   = ['win'],
 
            includes    = ['.', 'Include'],
            file_list   = ['crashreporting_static.waf_files'],
            win_file_list = ['crashreporting_static_win.waf_files'],
            use         = ['CrashHandler']
        )
    )
 
    uploader_file_list =  ['game_crash_uploader.waf_files']
    platform = bld.env['PLATFORM']
 
    if platform == 'project_generator':
        uploader_file_list.append('game_crash_uploader_win.waf_files')
        uploader_file_list.append('game_crash_uploader_unimplemented.waf_files')
    elif platform in ['win_x64_vs2017', 'win_x64_vs2019']:
        uploader_file_list.append('game_crash_uploader_win.waf_files')
    else:
        uploader_file_list.append('game_crash_uploader_unimplemented.waf_files')
 
    bld.CryQtApplication(
 
        # Settings
        target          = 'CrashReporting.Uploader',
        output_file_name = 'GameCrashUploader',
        file_list       = uploader_file_list,
        vs_filter       = 'Gems',
        includes        = ['Include'],
        platforms       = ['win'],
        configurations  = ['all'],
        use             = ['CrashUploaderSupport', 'AzCore'],
        disable_pch     = True,
        win_lib         = [ 'rpcrt4', 'version', 'powrprof', 'winhttp', 'user32', 'advapi32' ]
    )
```


Prerequisites: [owning section or bus context](gem-with-a-game-module.md).
