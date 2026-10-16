# Adding C\+\+ Code to a Lumberyard Game with Gems

<a id="source-adding-system-components"></a> <a id="source-adding-dependencies-to-a-gem"></a> <a id="source-adding-a-dependency-on-a-lumberyard-module"></a> <a id="source-adding-a-dependency-on-another-gem"></a>

Every fresh gem arrives with a default system component named **&lt;gem name&gt;*SystemComponent*. Tailor that system component however your needs dictate. Define as many EBuses as you need in order to talk to the system component. Should you want to bring in extra components, the component descriptor has to be added to the gem's AZ module ( `\Code\Source\<gem name>Module.cpp`). For more information, see [System Components](../../build-tools/system-components/smart-initialization-order.md) and [Creating System Components](../creating-system-components/creating-a-system-component-in-a-gem.md).

### Adding Dependencies to a Gem

Beyond depending on gem-specific third-party libraries, your gem can declare dependencies on Lumberyard Engine modules, other gems, or Lumberyard third-party libraries.

#### Adding a Dependency on a Lumberyard Module

You can set any gem up to depend on any of the Lumberyard framework modules below:
+ `AzCore`
+ `AzFramework`
+ `AzGameFramework`
+ `AzQtComponents`
+ `AzToolsFramework`
+ `GridMate`
+ `GridMateForTools`

The Waf `use` mechanism is what you use to declare a dependency on one of these Lumberyard modules. The sample `wscript` file below declares a dependency on `AzFramework`.

```
def build(bld):
    bld.DefineGem(
        # Add custom build options here
        includes    = [bld.Path('Code/CryEngine/CryAction')],
        use         = ['AzFramework'],
    )
```

#### Adding a Dependency on Another Gem

Making gem A depend on gem B is a matter of editing gem A's `gem.json` and wscript files. The example below shows the Twitch gem, which ships with Lumberyard, declaring a dependency on the [HttpRequestor gem](https://github.com/awsdocs/amazon-lumberyard-user-guide/blob/77518ef0203ea6089d7f60af39b329637d226a5b/doc_source/http-requestor-gem.md). You will find this `gems.json` file in the `lumberyard_installation\dev\Gems\Twitch\` directory.

```
{
    "GemFormatVersion": 3,
    "Uuid": "b63e64141fab40b791211ba257632e84",
    "Name": "Twitch",
    "DisplayName": "Twitch",
    "Version": "1.0.0",
    "LinkType": "Dynamic",
    "Summary": "Provides access to the Twitch Commerce SDK, social functions, login, chat, and other APIs.",
    "Tags": ["Twitch","Commerce","SDK","Social"],
    "IconPath": "preview.png",
    "Dependencies": [
        {
            "Uuid": "28479e255bde466e91fc34eec808d9c7",
            "VersionConstraints": [ "~>1.0" ],
            "_comment": "HttpRequestor"
        }
    ]
}
```

In its `Dependencies` section the Twitch gem names the HttpRequestor gem. That `Dependencies` section also carries a `VersionConstraints` section where you can pin versioning requirements.

To declare the dependency on HttpRequestor, the Twitch gem's wscript file relies on the `use` keyword:

```
def build(bld):
    import lumberyard_sdks

    file_list = []
    if lumberyard_sdks.does_platform_support_aws_native_sdk(bld):
        file_list.append('twitch.waf_files')
    else:
        file_list.append('lmbraws_unsupported.waf_files')
        
    bld.DefineGem(
        use         =   [   'HttpRequestor',
                            'LmbrAWS'
                        ],
        uselib      =   [   'TWITCHFSDK',
                            'AWS_CPP_SDK_CORE'
                        ],
        includes    =   [],
        
        file_list   = file_list,
        win_file_list = ['twitch_win.waf_files']
    )
```


Prerequisites: [owning section or bus context](creating-and-configuring-gems.md).
